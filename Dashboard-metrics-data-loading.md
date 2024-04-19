This page goes through the process of data extraction from Oracle (THE schema) and loading into Postgres (SILVA schema) for the **Dashboard** page on SILVA application.

# TL;DR;

- Asynchronous cron-job running **daily** at **11 PM** from **Monday to Friday**;
- **Data sources**:
  - **Source**: `THE` schema on **Oracle**
  - **Destiny**: `SILVA` schema on **Postgres**
- Tables read on Oracle:
  - `THE.OPENING`
  - `THE.RESULTS_ELECTRONIC_SUBMISSION`
  - `THE.RESULTS_AUDIT_EVENT`
  - `THE.STOCKING_EVENT_HISTORY`
  - `THE.ORG_UNIT`
  - `THE.RESULTS_AUDIT_ACTION_CODE`
- Tables loaded into Postgres:
  - `SILVA.OPENINGS_LAST_YEAR`
  - `SILVA.OPENINGS_ACTIVITY`
  - `SILVA.ORACLE_EXTRACTION_LOGS`
  - ℹ️ Both Postgres tables purposes are to store Dashboard data only
- **The job**:
  - Step 1: Read all required Oracle tables from the last 24 months, querying once to each table;
  - Step 2: Clean previous content on Postgres tables;
  - Step 3: Load data into Postgres tables;
  - Step 4: Clean previous logs stored;
  - Step 5: Saves all logs;
  - Step 6: There are no step 6. It's done!
- On average all the processes takes around 55 to 62 seconds. (On TEST, DBQ01)
- Monitoring
  - It's possible to request the last extraction logs through a REST API call
  - Here: https://nr-silva-281-backend.apps.silver.devops.gov.bc.ca/swagger-ui/index.html#/Dashboard%20Extraction%20(SILVA)/getLastExtractionLogs
  - You'll need a Bearer token with IDIR credentials
- It can be manually triggered?
  - Yes. There's a resource for that, can be requested through a POST request call.
  - Here: https://nr-silva-281-backend.apps.silver.devops.gov.bc.ca/swagger-ui/index.html#/Dashboard%20Extraction%20(SILVA)/startExtractionProcessManually
  - You'll need a Bearer token with IDIR credentials
  - **Only a few IDIR users can trigger this**

# Long version

## Cron-job

SILVA back end REST API is built on top of [Spring Boot](https://spring.io/projects/spring-boot), that provides scheduling capabilities out of the box. One of the options to work with schedules it's to use a `cron` expression. With that, creating jobs can be a simple process.

The expression defines when the job will run, here we can see: at 11 PM Monday to Friday. Here's the `java` implementation:

```java
@Component
public class JobName {

  @Scheduled(cron = "0 0 23 * * MON-FRI")
  public void extractDataForTheDashboard() {
    dashboardExtractionService.extractDataForTheDashboard();
  }
}
```

Take a look here to learn more:
- https://spring.io/guides/gs/scheduling-tasks
- https://www.baeldung.com/spring-scheduled-tasks
- https://docs.spring.io/spring-framework/reference/integration/scheduling.html#scheduling-cron-expression

## Data sources

The **source** database it's Oracle, `THE` schema. There's a JDBC connection over encrypted listeners providing reading capabilities.

The **destinity** database it's Postgres. This is a new database created for `SILVA` modernization, hosted on OpenShift. 

ℹ️ No tunning or improvements were made in terms of connection pooling, temporary data, or indexes. A single thread, on a single process was capable of getting it done.

## Tables read on Oracle

Here are all Oracles tables read for this process. By default it collects data from the **last 24 months**.

**Opening** table: `THE.OPENING`

```SQL
SELECT op.OPENING_ID AS openingId
  ,op.OPENING_STATUS_CODE AS openingStatusCode
  ,op.ENTRY_USERID AS entryUserId
  ,op.ENTRY_TIMESTAMP AS entryTimestamp
  ,op.UPDATE_TIMESTAMP AS updateTimestamp
  ,op.ADMIN_DISTRICT_NO AS adminDistrictNo
  ,op.RESULTS_SUBMISSION_ID AS resultsSubmissionId
  ,GREATEST(op.ENTRY_TIMESTAMP,op.UPDATE_TIMESTAMP) AS actionTimestamp
FROM THE.OPENING op
  WHERE op.ENTRY_TIMESTAMP >= ADD_MONTHS(SYSDATE, - ?1)
  OR op.UPDATE_TIMESTAMP >= ADD_MONTHS(SYSDATE, - ?1)
ORDER BY actionTimestamp DESC;
```

**Results electronic submission** table, for the free growing milestones, clientNumber filter: `THE.RESULTS_ELECTRONIC_SUBMISSION`

ℹ️ Note that here, only submission IDs present in the previous query result will be fetched.

```SQL
SELECT res.RESULTS_SUBMISSION_ID AS resultsSubmissionId
  ,res.CLIENT_NUMBER AS clientNumber
FROM THE.RESULTS_ELECTRONIC_SUBMISSION res
WHERE res.RESULTS_SUBMISSION_ID IN (?1);
```

**Results audit events** table, required tracking opening changes and history: `THE.RESULTS_AUDIT_EVENT`

```SQL
SELECT ra.RESULTS_AUDIT_ACTION_CODE AS resultsAuditActionCode
  ,ra.ACTION_DATE AS actionDate
  ,ra.ENTRY_TIMESTAMP AS entryTimestamp
  ,ra.ENTRY_USERID AS entryUserid
  ,ra.OPENING_ID AS openingId
  ,GREATEST(ra.ENTRY_TIMESTAMP,ra.ACTION_DATE) AS actionTimestamp
FROM THE.RESULTS_AUDIT_EVENT ra
WHERE ra.ENTRY_TIMESTAMP >= ADD_MONTHS(SYSDATE, - ?1)
  OR ra.ACTION_DATE >= ADD_MONTHS(SYSDATE, - ?1)
ORDER BY actionTimestamp DESC;
```

**Stocking event history** table, required for the history feature: `THE.STOCKING_EVENT_HISTORY`

```SQL
SELECT seh.RESULTS_AUDIT_ACTION_CODE AS resultsAuditActionCode
  ,seh.ENTRY_USERID AS entryUserid
  ,seh.OPENING_ID AS openingId
  ,seh.ENTRY_TIMESTAMP AS entryTimestamp
  ,seh.AMEND_EVENT_TIMESTAMP AS amendEventTimestamp
  ,GREATEST(seh.ENTRY_TIMESTAMP,seh.AMEND_EVENT_TIMESTAMP) AS actionTimestamp
FROM THE.STOCKING_EVENT_HISTORY seh
  WHERE seh.ENTRY_TIMESTAMP >= ADD_MONTHS(SYSDATE, - ?1)
  OR seh.AMEND_EVENT_TIMESTAMP  >= ADD_MONTHS(SYSDATE, - ?1)
ORDER BY actionTimestamp DESC;
```

**Organization Units** table, required to provide district names: `THE.ORG_UNIT`

```SQL
SELECT ou.ORG_UNIT_NO AS orgUnitNo
  ,ou.ORG_UNIT_CODE AS orgUnitCode
  ,ou.ORG_UNIT_NAME AS orgUnitName
FROM THE.ORG_UNIT ou
WHERE ou.ORG_UNIT_NO IN (?1);
```

ℹ️ Note that here, only Org Units present in the openings query result will be fetched.

**Results Audit Action Code** table, required to provide descriptions of user's actions: `THE.RESULTS_AUDIT_ACTION_CODE`

```SQL
SELECT raac.RESULTS_AUDIT_ACTION_CODE AS resultsAuditActionCode
  ,raac.DESCRIPTION AS description
  FROM THE.RESULTS_AUDIT_ACTION_CODE raac 
WHERE raac.RESULTS_AUDIT_ACTION_CODE IN (?1);
```
ℹ️ Note that here, only action codes present in both audit and stocking events queries results will be fetched.

## Tables loaded into Postgres

For data loading, the process happened differently, using tools such as **Hibernate ORM** and **JPA**. Hibernate provides Object-relational Mapping for Java classes, where developers can write Java code and Hibernate turns that into SQL code. JPA use to stand for *Java Persistence API*, but it got improved and replaced by Jakarta, now it means *Jakarta Persistence API*.

That means there's no SQL code written for data loading. Simply calling Java-defined classes and interfaced does the trick.

Code samples:

```java
// Table definition
@Entity
@Table(name = "openings_last_year")
public class OpeningsLastYearEntity {
  @Id
  @Column(name = "opening_id")
  private Long openingId;

  /* ... more columns ...*/
}

// Interface for database access - no SQL code required, it'll be generated
public interface OpeningsLastYearRepository extends JpaRepository<OpeningsLastYearEntity, Long> {

  List<OpeningsLastYearEntity> findAllByOpeningIdInList(List<Long> openingIdList);
}

// Then we can do
openingsLastYearRepository.deleteAll();
openingsLastYearRepository.saveAllAndFlush(openingsLastYearMap.values());

```

Take a look here for more:
- https://hibernate.org/
- https://spring.io/projects/spring-data-jpa

## Monitoring

The table `ORACLE_EXTRACTION_LOGS` stores all the log messages, including warnings and possible data inconsistencies found. Only logs from the last extraction will be stored.

There are two API endpoints that allows request logs or manually triggering the job

![2024-04-18_18-14](https://github.com/bcgov/nr-silva/assets/2219519/81b5d888-6fdc-40db-aa69-9ff725ada8b5)

Here's how they look like on a request response:

![2024-04-18_18-14_1](https://github.com/bcgov/nr-silva/assets/2219519/2767dd75-d2a7-4857-9e67-9e7f7f1d6faf)

For the manual trigger, only a few teammembers and managers can request with their IDIR usernames.

# Notes

This is a work-in-progress. And this code have not ran in PROD yet. You can expect updates soon.