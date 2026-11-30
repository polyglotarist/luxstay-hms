# Step 8 Documentation — Logging, health checks and the production profile ✅

Every log line of a request carries one correlation ID. Production writes JSON logs and reads its settings from environment variables.

1. Create the branch:
   ```bash
   git switch main && git pull
   git switch -c feature/step-8-logging
   ```

2. Create `config/CorrelationIdFilter.java`:
   ```java
   package com.luxstay.hms.config;

   @Component
   @Order(Ordered.HIGHEST_PRECEDENCE)
   public class CorrelationIdFilter extends OncePerRequestFilter {

       public static final String HEADER = "X-Correlation-Id";
       public static final String MDC_KEY = "correlationId";

       private static final Pattern VALID_ID = Pattern.compile("[A-Za-z0-9-]{1,64}");

       @Override
       protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                       FilterChain chain) throws ServletException, IOException {
           String id = Optional.ofNullable(request.getHeader(HEADER))
               .filter(h -> VALID_ID.matcher(h).matches())
               .orElseGet(() -> UUID.randomUUID().toString());
           MDC.put(MDC_KEY, id);
           response.setHeader(HEADER, id);
           try {
               chain.doFilter(request, response);
           } finally {
               MDC.remove(MDC_KEY);
           }
       }
   }
   ```
   - *A valid incoming `X-Correlation-Id` (1–64 letters, digits or dashes) is reused; anything else is replaced with a new UUID, so callers can't inject line breaks into the logs. Either way it's returned in the response.*
   - *MDC is a per-request store that the logger adds to each line. `finally` clears it, because server threads are reused.*
   - *`HIGHEST_PRECEDENCE` runs it before Spring Security, so even a 401 carries an ID.*

3. Append to `src/main/resources/application.yaml` (at the left margin, not indented under `app:`):
   ```yaml
   logging:
     pattern:
       correlation: "[%X{correlationId:-}] "
     level:
       com.luxstay.hms: INFO

   management:
     endpoints:
       web:
         exposure:
           include: health,info,metrics
   ```
   - *Local log lines now include `[3f2a…]`, the request's correlation ID (`[]` outside a request).*
   - *Spring Boot 4 already adds the `liveness` and `readiness` health groups, so no `probes` setting is needed.*
   - Check: `curl -i -H "X-Correlation-Id: my-test-123" http://localhost:8080/actuator/health` → `200`, `{"status":"UP"}` and the same header back.

4. Create `src/main/resources/application-prod.yaml`:
   ```yaml
   spring:
     datasource:
       url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME}
       username: ${DB_USERNAME}
       password: ${DB_PASSWORD}
     jpa:
       hibernate:
         ddl-auto: validate
       open-in-view: false
     flyway:
       enabled: true

   logging:
     structured:
       format:
         console: logstash

   springdoc:
     api-docs:
       enabled: ${SWAGGER_ENABLED:false}
     swagger-ui:
       enabled: ${SWAGGER_ENABLED:false}
   ```
   - *`logstash` (built into Spring Boot, no extra dependency) writes each log line as JSON, which CloudWatch can search by field, including `correlationId`.*
   - *Swagger is off in production unless `SWAGGER_ENABLED=true`; staging turns it on.*

5. Try the production profile locally (database running):
   ```bash
   set -a; source .env; set +a
   SPRING_PROFILES_ACTIVE=prod DB_HOST=localhost DB_NAME=luxstay DB_USERNAME=luxstay \
   DB_PASSWORD="$POSTGRES_PASSWORD" APP_JWT_SECRET=$(openssl rand -base64 32) \
   ./mvnw spring-boot:run
   ```
   - *The first line loads the local database password from `.env`.*
   - *The log is now JSON lines, and the SpringDoc warnings are gone. `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/v3/api-docs` → `404`. Stop with **Ctrl + C**.*
   - *The dev users aren't created in `prod`; `DevDataSeeder` is `@Profile("local")`.*

6. Create `src/test/java/com/luxstay/hms/unit/CorrelationIdFilterTest.java`:
   ```java
   class CorrelationIdFilterTest {

       private final CorrelationIdFilter filter = new CorrelationIdFilter();

       @Test
       void doFilter_withValidIncomingId_reusesIt() throws Exception {
           MockHttpServletRequest request = new MockHttpServletRequest();
           request.addHeader(CorrelationIdFilter.HEADER, "abc-123");
           MockHttpServletResponse response = new MockHttpServletResponse();

           filter.doFilter(request, response, new MockFilterChain());

           assertThat(response.getHeader(CorrelationIdFilter.HEADER)).isEqualTo("abc-123");
       }

       @Test
       void doFilter_withoutId_generatesOneAndClearsMdc() throws Exception {
           MockHttpServletResponse response = new MockHttpServletResponse();

           filter.doFilter(new MockHttpServletRequest(), response, new MockFilterChain());

           assertThat(response.getHeader(CorrelationIdFilter.HEADER)).isNotBlank();
           assertThat(MDC.get(CorrelationIdFilter.MDC_KEY)).isNull();
       }

       @Test
       void doFilter_withInvalidId_replacesIt() throws Exception {
           MockHttpServletRequest request = new MockHttpServletRequest();
           request.addHeader(CorrelationIdFilter.HEADER, "bad\nid");
           MockHttpServletResponse response = new MockHttpServletResponse();

           filter.doFilter(request, response, new MockFilterChain());

           assertThat(response.getHeader(CorrelationIdFilter.HEADER)).isNotEqualTo("bad\nid");
       }
   }
   ```
   - *The MDC check proves the ID is cleared after the request, so it can't leak into the next one.*

7. Let the health probes through without a token. In `SecurityConfig`, change the public path `"/actuator/health"` to:
   ```java
   "/actuator/health", "/actuator/health/**",
   ```
   Then create `src/test/java/com/luxstay/hms/integration/ActuatorIT.java`:
   ```java
   @SpringBootTest
   @AutoConfigureMockMvc
   @Import(TestcontainersConfiguration.class)
   class ActuatorIT {

       @Autowired MockMvc mockMvc;

       @Test
       void healthProbes_withoutToken_return200() throws Exception {
           mockMvc.perform(get("/actuator/health")).andExpect(status().isOk());
           mockMvc.perform(get("/actuator/health/liveness")).andExpect(status().isOk());
           mockMvc.perform(get("/actuator/health/readiness")).andExpect(status().isOk());
       }

       @Test
       void metrics_withoutToken_returns401() throws Exception {
           mockMvc.perform(get("/actuator/metrics")).andExpect(status().isUnauthorized());
       }
   }
   ```
   - *Without `/**`, `/actuator/health/readiness` returns 401, and an AWS health check pointed at it would mark every task unhealthy.*
   - *Health only reports `UP`/`DOWN`, so it's safe to leave open; `metrics` and `info` still need a token.*

8. Logging rules for all later steps:
   - *`log.info` for business events: "Reservation LX7K2P9Q created".*
   - *`log.warn` for rejected business rules: "Double booking attempt on room 412".*
   - *`log.error` only for failures someone must act on.*
   - *Never log passwords, tokens, card numbers or full emails; log ids instead.*

9. Run `./mvnw verify`, tick Step 8 in the README, push, and open the PR `feat: Step 8 – logging and production profile`.
