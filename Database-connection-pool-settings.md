This page aims to give you more information regarding SILVA backend databases connections configurations and settings.

# Databases

First we want to mention that SILVA has **two** different databases.

1. Oracle (on `THE` schema, connecting on DBQ01 on TEST and DPB01 on PROD)
2. Postgres (on `SILVA` schema. This database is runs on OpenShift)

Both connections are stablished through JDBC, where **Oracle** goes over an encrypted listener signed with certificate, and **Postgres** goes over local connection, since the SILVA application runs on the same container group, on OpenShift.

# The Connection Pool settings

Both two databases have their own Connection Pool settings, that are managed separatelly by the application and the database itself. These are the values currently in use for both connection pools:

- `connectionTimeout = 90000` (90000 milliseconds or 90 seconds)
- `idleTimeout = 60000` (60000 milliseconds or 60 seconds)
- `maxLifetime = 120000` (120000 milliseconds or 120 seconds)
- `keepaliveTime = 30000` (30000 milliseconds or 30 seconds)
- `minimumIdle = 1`
- `maximumPoolSize = 1`

✅ These values were found after hours of work with the DBAs, specially with John! Kudos to John for all the hard work and patience quering data and following connections sessions on Oracle!

If you'd like to learn more about those (and more possible) options, please head over to Hikari page: https://github.com/brettwooldridge/HikariCP

# Recommendations

We strongly recommend you to follow https://github.com/bcgov/nr-oracle-service repo if you'll be working with Oracle, JDBC and the Encrypted listeners connection on your end. That's a sample service written in Java with Quarkus and GraalVM.

if you already have a service in place with another framework, for example, Spring Boot, you can take advantage of the same configurations properties for the connection pool. Both services use **Hikari** for that.

# Lessons learned

SILVA Oracle user works with a limit of 20 open sessions at a time. But we didn't realize the amount of containers running on `DEV`, `TEST` and `PROD` plus the pool settings.

Before the change, we use to work with a maximumPoolSize of `3` per container/instance. And Both `TEST` and `PROD` required a minimum of `3` container/instances. That means 9 sessions were being taken by `TEST` and more 9 by `PROD`. Having only 2 available for `DEV`. And making impossible to deploy new instances without having to **kill** existing ones.

After changing maximumPoolSize to 1, we got our problems solved.

That's is. We hope you can find some light in here. 