# 4.0.0
- Upgrade to Quarkus 4.0

# 3.39.1
- breaking changes in Repository fixed, still tagged as experimental https://quarkus.io/guides/quarkus-data-hibernate
  - kapt("org.hibernate.orm:hibernate-processor") => kapt("io.quarkus:quarkus-data-processor")
  - PanacheRepository.Managed<> => ManagedRepository.CustomId<>
  - Fixed multiple Archunit Tests
  
# 3.38.2
- upgrade to latest Quarkus
- quarkus.observability.lgtm.enabled=false, to avoid APP Startup crash without Docker
- Replacement of all quarkus-reasteasy dependencies with quarks-rest (https://quarkus.io/guides/rest-migration/)
- Removal and Rewrite of HTTPInterceptor and AdapterConfiguration, to remove JBoss imports (yuck)

# 3.24.4
- Upgrade of Quarkus

# 3.24.3
- Upgrade of Quarkus

# 3.24.1
- Upgrade of Quarkus
- Replaced Panache with Jakarta DAta

# 3.22.3
- Upgrade of Quarkus
- Native images are now arm only

# 3.19.0
- Upgrade of Quarkus

# 3.15.0
- Upgrade to Quarkus 3.15.0
- Parity with Spring Boot Application
- OrganizationId handling added

# 3.10.1
- Upgrade to Quarkus 3.10.2

# 3.10.0
- Upgrade to Quarkus 3.10.0
- Parity with Spring Boot Example concerning Tenant Handling, Basic Auth ....

# 3.7.4
- Upgrade to Quarkus 3.7.4 
- release plugin added

# 3.4.0
- Upgrade to Quarkus 3.4.0
- Java 21 Compatibility

# 3.0.0
- Upgrade to Quarkus 3.0.0
- maven build (re) moved to doc/maven in favour of gradle
- kicked lombok in favour of java records
- schema multi tenancy

# 2.0.1
- Upgrade to Quarkus 2.14.0

# 2.0.0
- Parity with Quarkus Version

- Upgrade to Quarkus 2.11.1
- Upgrade to Java 17

# 1.2.3
- Upgrade to Quarkus 2.10.2
- Address 1:1 Relation added
- removed Jasypt Database Encryption

# 1.2.2
- Upgrade to Quarkus 2.7.5
- Upgrade to Lombok 1.18.22
- Jaeger Tracing Connection Error Logging disabled
- HttpInterceptor for Username and TenantId
                                  
# 1.2.0
- Upgrade to Quarkus 2.5.3
- build updated to jdk 17

# 1.1.1
- Upgrade to Graalvm 21.2 for Arm64
- Upgrade to Quarkus 2.2.1
- Circuit Breaker Enabled property added
- Exceptionhandler now returns error 500 in case of unhandled exceptions

# 1.1.0
- Jasypt Database Encryption added

# 1.0.6
- Upgrade to Quarkus 2.0.3
- Jaeger Opentracing added
- Multi Tenancy added

# 1.0.5
- Auditing added
- Cache removed
- added CalleService.sayMyName instead of isAlive
- upgrade to Quarkus 2.0

# 1.0.4
- CalleeService Call added
- Resilience added
- Security added
- Duration Logger Interceptor added                          
- Database Provisioning Toggle added

# 1.0.3
- sync with quarkus variant
- DurationLog added

# 1.0.1
- Flyway added
- Prometheus added
- Cache added
- ExceptionHandler added

# 1.0.0
- initial version