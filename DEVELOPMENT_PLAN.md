# Event Ticket Booking Service: Full Development Guide

This is the "how" companion to `PROJECT_PLAN.md` (the checklist). Each phase has:

- **Goal:** what you will have at the end
- **Learn first:** concepts and search terms, with the minimum you need
- **Steps:** exact things to do, in order
- **Code skeletons:** starting points, not finished code. Type them yourself and understand each line
- **Verify:** how to prove it works
- **Interview angle:** what you can now answer

**Rules of this project**
1. Write the code yourself. Copying a skeleton line by line is fine only if you can explain every line afterwards.
2. Commit after every small step with a clear message.
3. Never move on if the Verify section fails.
4. When you are stuck for more than 30 minutes, ask for help with: what you tried, the exact error, the relevant code.

**Time rhythm (about 18 hrs/week)**
- Weekdays (2 hrs): 45 min learn (reading or SQL practice), 75 min build.
- Weekends (4 hrs): two 2-hour build blocks, plus the weekly review below.
- Weekly review (15 min on Sunday): tick off `PROJECT_PLAN.md`, update the progress log, write down one thing you learned.

**Note on versions:** your project runs Spring Boot 4.x (Spring Framework 7, Hibernate 7, Jakarta EE namespaces). Some import paths and starter names differ from older tutorials, especially for tests and auto-configuration. If a tutorial's import does not compile, let your IDE suggest the right one, and check the Spring Boot reference documentation for your version.

---

## Phase 0: Environment and Habits (done, plus a few touches)

**Goal:** a working, committed, pushed skeleton.

Already done: Docker Desktop, Postgres 16 container, Spring Boot project, Flyway, timezone fix, GitHub repo.

**Finish these small items**

1. **Timezone fix.** Make sure `TimeZone.setDefault(TimeZone.getTimeZone("Asia/Kolkata"))` is the first line in `main`. In Phase 7 we will replace this with config.
2. **README.md.** Add a title and one line: what the project does.
3. **Packages.** Create this structure under `com.lasttry.event_ticket_booking_service`:
   ```
   controller/    REST endpoints only, no business logic
   service/       business logic and transactions
   repository/    Spring Data interfaces
   domain/        JPA entities
   dto/           request and response objects
   exception/     custom exceptions and the global handler
   config/        Spring configuration classes
   ```
   Why: this is the layered architecture. Interviewers expect it, and it is the base for SOLID later.
4. **Health check.** Add a tiny controller with `GET /api/ping` returning `"ok"`. Hit it in the browser or Postman.
5. **Tools.** Install Postman or use the VS Code REST Client or IntelliJ HTTP client. You will test APIs constantly.

**Verify:** `GET http://localhost:8080/api/ping` returns `ok`. The repo is pushed.

---

## Phase 1: Database Foundations and Schema (Weeks 1-2)

**Goal:** a correct, constrained schema created by Flyway, plus SQL skills you can talk about.

### Learn first (do these in parallel with the build)

| Topic | Search / resource | Why |
|---|---|---|
| SQL basics | SQLBolt lessons 1-12 | SELECT, WHERE, JOIN, GROUP BY |
| Keys and relationships | "primary key foreign key one-to-many" | Schema design |
| Constraints | "postgres NOT NULL UNIQUE CHECK" | Data safety |
| Data types | "postgres numeric vs float money" | Avoid bugs |
| Indexes (intro) | "what is a database index B-tree" | Performance |
| Normalization (intro) | "1NF 2NF 3NF simple explanation" | Why we split tables |

Practice: 3 to 4 SQL problems daily (LeetCode SQL 50 or HackerRank SQL).

### Step 1.1: Understand the domain in plain language

- A **venue** is a place with a capacity.
- An **event** happens at one venue at a time.
- An event has several **ticket types** (General, VIP), each with a price and a quantity.
- A **user** makes a **booking**.
- A booking contains one or more **booking items**: "2 x VIP, 3 x General".

Why `booking_items` is separate from `bookings`: one booking has many items, so the items need their own table (one-to-many).

### Step 1.2: Try designing it yourself first

On paper, for each table list columns, types, primary key, foreign keys, and constraints. Then compare with the reference below.

### Step 1.3: Reference schema (compare with yours after trying)

File: `src/main/resources/db/migration/V2__create_schema.sql`

```sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         VARCHAR(255) NOT NULL UNIQUE,
    full_name     VARCHAR(150) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role          VARCHAR(20)  NOT NULL DEFAULT 'USER',
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE venues (
    id       BIGSERIAL PRIMARY KEY,
    name     VARCHAR(200) NOT NULL,
    city     VARCHAR(100) NOT NULL,
    address  VARCHAR(300),
    capacity INT NOT NULL CHECK (capacity > 0)
);

CREATE TABLE events (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    description TEXT,
    venue_id    BIGINT NOT NULL REFERENCES venues(id),
    start_time  TIMESTAMPTZ NOT NULL,
    end_time    TIMESTAMPTZ NOT NULL,
    status      VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (end_time > start_time)
);

CREATE TABLE ticket_types (
    id                 BIGSERIAL PRIMARY KEY,
    event_id           BIGINT NOT NULL REFERENCES events(id),
    name               VARCHAR(100) NOT NULL,
    price              NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    total_quantity     INT NOT NULL CHECK (total_quantity >= 0),
    available_quantity INT NOT NULL CHECK (available_quantity >= 0),
    version            BIGINT NOT NULL DEFAULT 0,
    UNIQUE (event_id, name),
    CHECK (available_quantity <= total_quantity)
);

CREATE TABLE bookings (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL,
    total_amount    NUMERIC(12,2) NOT NULL CHECK (total_amount >= 0),
    idempotency_key VARCHAR(100) UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE booking_items (
    id             BIGSERIAL PRIMARY KEY,
    booking_id     BIGINT NOT NULL REFERENCES bookings(id),
    ticket_type_id BIGINT NOT NULL REFERENCES ticket_types(id),
    quantity       INT NOT NULL CHECK (quantity > 0),
    unit_price     NUMERIC(10,2) NOT NULL CHECK (unit_price >= 0)
);

CREATE INDEX idx_events_venue     ON events(venue_id);
CREATE INDEX idx_events_start     ON events(start_time);
CREATE INDEX idx_ticket_event     ON ticket_types(event_id);
CREATE INDEX idx_bookings_user    ON bookings(user_id, created_at DESC);
CREATE INDEX idx_items_booking    ON booking_items(booking_id);
```

**Design decisions you should be able to explain**

- `NUMERIC` for money, never `double`, because floating point cannot represent decimals exactly.
- `available_quantity` lives on `ticket_types`, with a `CHECK` so the database itself refuses to go below zero. This is your last line of defense against overselling.
- `unit_price` is copied into `booking_items` because the ticket price may change later, but a past booking must keep the price paid.
- `idempotency_key` is `UNIQUE` so a retried request cannot create a second booking.
- `version` on `ticket_types` is for optimistic locking in Phase 3.
- `TIMESTAMPTZ` stores an exact moment independent of timezone.
- Foreign keys are indexed manually, because Postgres does not index them automatically.

### Step 1.4: Run the migration

1. Save the file as `V2__create_schema.sql` (two underscores).
2. Run the app. Flyway applies it.
3. Never edit an applied migration. Add `V3__...` for any change. Flyway checks checksums and will refuse to start if an applied file changed.

### Step 1.5: Explore in psql

```powershell
docker exec -it booking-db psql -U booking_user -d booking
```
```
\dt              list tables
\d ticket_types  describe a table, including constraints and indexes
```

Insert sample data by hand and try to break the rules:
```sql
INSERT INTO venues (name, city, capacity) VALUES ('Indira Gandhi Arena', 'Delhi', 14000);
INSERT INTO venues (name, city, capacity) VALUES ('Bad Venue', 'Delhi', -5);  -- must fail
```
Try violating each constraint once. Seeing the error messages is how constraints become real to you.

### Step 1.6: JPA entities

For each table, create an entity in `domain/`. Key points:

```java
@Entity
@Table(name = "ticket_types")
public class TicketType {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "event_id")
    private Event event;

    private String name;
    private BigDecimal price;
    private int totalQuantity;
    private int availableQuantity;

    @Version
    private Long version;

    // constructor, getters; avoid Lombok @Data on entities
}
```

Rules for entities:
- Use `BigDecimal` for money.
- Make every `@ManyToOne` `LAZY`.
- Do not use Lombok `@Data` on entities (it breaks `equals/hashCode` and `toString` with lazy relations). Use `@Getter` and `@Setter` carefully.
- With `ddl-auto: validate`, Hibernate checks that your entities match the tables. A startup error here means your entity and migration disagree, which is useful.
- Use enums for status with `@Enumerated(EnumType.STRING)`.

### Step 1.7: Repositories

```java
public interface VenueRepository extends JpaRepository<Venue, Long> {}
public interface EventRepository extends JpaRepository<Event, Long> {}
```

### Step 1.8: CRUD APIs (venues first, then events)

Build in this order: Venue, then Event, then TicketType. For each:

1. **DTOs** (use Java `record`s):
   ```java
   public record CreateVenueRequest(
       @NotBlank String name,
       @NotBlank String city,
       String address,
       @Min(1) int capacity) {}

   public record VenueResponse(Long id, String name, String city, int capacity) {}
   ```
2. **Service**: maps DTO to entity, saves, maps back. Never return entities from controllers.
3. **Controller**: `POST /api/venues`, `GET /api/venues/{id}`, `GET /api/venues`, `PUT`, `DELETE`.
4. **Validation**: `@Valid` on request bodies.
5. **Global exception handler** in `exception/`:
   ```java
   @RestControllerAdvice
   public class GlobalExceptionHandler {
       @ExceptionHandler(ResourceNotFoundException.class)
       ResponseEntity<ApiError> notFound(ResourceNotFoundException ex) { ... 404 ... }

       @ExceptionHandler(MethodArgumentNotValidException.class)
       ResponseEntity<ApiError> invalid(...) { ... 400 with field errors ... }
   }
   ```
   Return a consistent error shape: `timestamp, status, message, path`.
6. **Event creation rule**: the venue must exist. Throw `ResourceNotFoundException` if not.

### Verify (Phase 1)

- [ ] All tables exist with constraints; you broke each constraint at least once on purpose.
- [ ] CRUD works for venues, events, ticket types through Postman.
- [ ] Invalid input returns 400 with a clear message; a missing record returns 404.
- [ ] `ddl-auto: validate` passes.
- [ ] You can explain primary key, foreign key, one-to-many, NOT NULL, UNIQUE, CHECK, and why `NUMERIC` is used.

### Interview angle
"How did you design the schema?", "Why not store money as double?", "What are foreign keys and why index them?", "Why does Flyway forbid editing applied migrations?"

---

## Phase 2: Queries, Indexes and JPA Done Right (Weeks 3-4)

**Goal:** fast, correct queries, and proof that you understand the N+1 problem and indexes.

### Learn first

| Topic | Search term |
|---|---|
| Joins | "inner join vs left join explained" |
| Pagination | "spring data jpa Pageable Page Slice" |
| N+1 problem | "hibernate n+1 problem fetch join entity graph" |
| EXPLAIN | "postgres explain analyze seq scan index scan" |
| Indexes | "when does postgres use an index composite index" |
| JPQL | "spring data jpa @Query JPQL" |

### Step 2.1: Seed realistic data

Create a seed script (a dev-only migration, or an `ApplicationRunner` under a `dev` profile) that inserts, for example, 50 venues, 20,000 events and 60,000 ticket types. Generate rows with SQL's `generate_series`:

```sql
INSERT INTO events (name, venue_id, start_time, end_time, status)
SELECT 'Event ' || g,
       (random()*49 + 1)::int,
       now() + (g || ' hours')::interval,
       now() + ((g + 3) || ' hours')::interval,
       'PUBLISHED'
FROM generate_series(1, 20000) g;
```
(Adjust to match your IDs.) Without volume, indexes cannot show any difference.

### Step 2.2: List events with filters and pagination

```java
Page<Event> findByStatusAndStartTimeAfter(EventStatus status, Instant after, Pageable pageable);
```
API: `GET /api/events?city=Delhi&page=0&size=20&sort=startTime`.

Return a page DTO containing `content`, `page`, `size`, `totalElements`.

### Step 2.3: Reproduce and fix the N+1 problem

1. Write an endpoint that lists events and includes each venue name.
2. With `show-sql: true`, count the queries when `venue` is lazy and you touch `event.getVenue().getName()` in a loop. You will see 1 query for events plus N queries for venues. That is N+1.
3. Fix it with a fetch join:
   ```java
   @Query("select e from Event e join fetch e.venue where e.status = :status")
   List<Event> findPublishedWithVenue(EventStatus status);
   ```
   or `@EntityGraph(attributePaths = "venue")`.
4. Count the queries again: 1.
5. Note the pagination caveat: fetch joining a collection with pagination causes in-memory paging. Joining a single `@ManyToOne` is fine.

Write a short note (put it in your README) with the before and after query counts.

### Step 2.4: Index experiment with EXPLAIN

1. Pick a query, such as events in a city within a date range.
2. Run `EXPLAIN ANALYZE <query>;` before adding any index and save the output.
3. Look for `Seq Scan` and the execution time.
4. Add an index, for example:
   ```sql
   CREATE INDEX idx_events_status_start ON events(status, start_time);
   ```
   as a new migration `V3__...`.
5. Run `EXPLAIN ANALYZE` again. Look for `Index Scan` and compare timings.
6. Test whether the column order of a composite index matters by swapping the columns.

Record the before and after in your README. This is one of your best interview stories.

### Step 2.5: SOLID refactor checkpoint

Review your services:
- Does each class have one reason to change (S)?
- Are controllers free of business logic?
- Do services depend on repository interfaces (D)?

Fix any violations now, while the code is small.

### Verify (Phase 2)

- [ ] Pagination and filters work.
- [ ] You have a recorded N+1 before/after.
- [ ] You have a recorded EXPLAIN before/after with an index.
- [ ] You can explain joins, indexes, and when an index is not used.

### Interview angle
"What is the N+1 problem?", "How do you find a slow query?", "What is a composite index and does column order matter?", "Lazy vs eager loading?", "Offset pagination vs keyset pagination?"

---

## Phase 3: Booking, Transactions and Concurrency (Weeks 5-6)

**Goal:** a booking flow that never oversells, and three proven ways to guarantee it.

This is the heart of the project and your strongest interview material. Take your time.

### Learn first

| Topic | Search term |
|---|---|
| ACID | "ACID properties database simple" |
| Transactions in Spring | "spring @Transactional propagation rollback" |
| Isolation levels | "read committed vs repeatable read vs serializable postgres" |
| Race condition / lost update | "lost update problem database" |
| Optimistic locking | "JPA @Version optimistic locking" |
| Pessimistic locking | "SELECT FOR UPDATE JPA PESSIMISTIC_WRITE" |
| Idempotency | "idempotent API idempotency key" |
| Java concurrency (for tests) | "ExecutorService CountDownLatch" |

Key ideas in plain words:
- **Transaction:** a group of DB steps that all succeed or all fail.
- **Race condition:** two requests read "1 ticket left" at the same time, both book it, and you sell 2.
- **Optimistic locking:** assume conflicts are rare; detect them at save time using a version number, and retry.
- **Pessimistic locking:** lock the row first so others wait.
- **Atomic update:** let the database check and decrement in one statement.

### Step 3.1: Booking API design

`POST /api/bookings` with a header `Idempotency-Key: <uuid>` and body:
```json
{
  "items": [
    { "ticketTypeId": 1, "quantity": 2 },
    { "ticketTypeId": 2, "quantity": 3 }
  ]
}
```
Response: booking id, status, items, total amount.

(Until Phase 6 adds login, pass `userId` in the request body or a header. Then switch to the authenticated user.)

### Step 3.2: First version, deliberately naive

Write `BookingService.createBooking(...)` in a `@Transactional` method:

1. Load each ticket type.
2. If `availableQuantity < quantity`, throw `InsufficientTicketsException` (409 Conflict).
3. Subtract the quantity, save.
4. Create `Booking` and `BookingItem` rows (copy `unit_price`).
5. Compute the total.
6. Return the DTO.

Idempotency: if a booking with the same `idempotency_key` already exists, return that booking instead of creating another.

### Step 3.3: Prove the bug (this step is the lesson)

Write a test that fires many bookings at once for a ticket type with 10 tickets:

```java
@Test
void doesNotOversell() throws Exception {
    int threads = 50;
    ExecutorService pool = Executors.newFixedThreadPool(threads);
    CountDownLatch ready = new CountDownLatch(threads);
    CountDownLatch go = new CountDownLatch(1);
    List<Future<Boolean>> results = new ArrayList<>();

    for (int i = 0; i < threads; i++) {
        results.add(pool.submit(() -> {
            ready.countDown();
            go.await();
            try { bookingService.createBooking(request()); return true; }
            catch (Exception e) { return false; }
        }));
    }
    ready.await();
    go.countDown();
    // count successes, then assert: successes == 10 and available == 0
}
```

Run it against the naive version. It will usually fail (more than 10 successes, or the CHECK constraint violation). That is the race condition you just reproduced. Save the output.

### Step 3.4: Fix 1, optimistic locking

You already have `@Version` on `TicketType`. Hibernate adds `WHERE version = ?` to updates. If two transactions change the same row, one fails with `ObjectOptimisticLockingFailureException`.

1. Catch that exception and retry the booking a few times (Spring Retry or a simple loop), or return 409.
2. Re-run the test. Successes must equal 10 exactly.
3. Note the trade-off: great when conflicts are rare, wasteful retries when a hot event is contested.

### Step 3.5: Fix 2, pessimistic locking

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select t from TicketType t where t.id = :id")
Optional<TicketType> findByIdForUpdate(Long id);
```
Postgres runs `SELECT ... FOR UPDATE`; other transactions wait until you commit.

1. Switch the service to use it. Lock rows in a consistent order (sort by `ticketTypeId`) to avoid **deadlocks**. Explain this in your README.
2. Re-run the test. Successes must equal 10.
3. Trade-off: simple and correct under heavy contention, but requests queue up and throughput drops.

### Step 3.6: Fix 3, atomic conditional update

```java
@Modifying
@Query("""
  update TicketType t
     set t.availableQuantity = t.availableQuantity - :qty
   where t.id = :id and t.availableQuantity >= :qty
""")
int decrementIfAvailable(Long id, int qty);
```
If it returns 0, there were not enough tickets. No read-then-write gap exists at all, so this is often the fastest option.

Note: bulk updates bypass the entity version and the persistence context. Explain that in your notes.

### Step 3.7: Compare the three and choose

Write a small table in your README: correctness, throughput under contention, complexity, failure behavior. Pick one as the default and keep the others behind a strategy (this is a nice use of the Strategy pattern and the Open/Closed principle: `StockReservationStrategy` interface with three implementations).

### Step 3.8: Transaction details to learn here

- Why `@Transactional` on a `private` method does nothing (proxies), and why calling a transactional method from the same class bypasses it (self-invocation).
- Default rollback is only for runtime exceptions; learn `rollbackFor`.
- Test that a failure halfway through a booking (for example the second ticket type has too few tickets) rolls back the first decrement too.

### Step 3.9: Isolation levels experiment

Open two `psql` sessions and manually reproduce, under Read Committed and then Repeatable Read:
1. Session A: `BEGIN; SELECT available_quantity FROM ticket_types WHERE id=1;`
2. Session B: update and commit.
3. Session A: select again, and compare the results.

Write down what you observe for each isolation level.

### Step 3.10: Seat holds that expire (optional but strong)

Add a `PENDING` booking status. Reserve tickets for 10 minutes. A `@Scheduled` job releases expired `PENDING` bookings and returns tickets. Learn `@EnableScheduling`, and note that with multiple app instances you would need a lock, for example ShedLock, to avoid double processing.

### Verify (Phase 3)

- [ ] The concurrency test fails on the naive version and passes on all three fixes.
- [ ] A partial failure rolls back the whole booking.
- [ ] A repeated request with the same idempotency key returns the same booking.
- [ ] `available_quantity` can never be negative (the DB `CHECK` also protects it).
- [ ] You can explain optimistic vs pessimistic vs atomic update, with trade-offs.

### Interview angle
"How do you prevent double booking?", "Optimistic vs pessimistic locking?", "What are isolation levels?", "What is a deadlock and how do you avoid it?", "What is idempotency?", "Why does `@Transactional` sometimes not work?"

---

## Phase 4: Design Patterns and Clean Code (Week 7)

**Goal:** apply SOLID and LLD patterns where they genuinely fit, not for decoration.

### Learn first
"SOLID principles with Java examples", "Strategy pattern", "Factory pattern", "Builder pattern", "Observer pattern Spring events".

### Step 4.1: Payment strategy (Strategy, Open/Closed, Dependency Inversion)

```java
public interface PaymentGateway {
    PaymentResult charge(BigDecimal amount, PaymentDetails details);
    PaymentMethod method();
}

@Component class UpiPaymentGateway implements PaymentGateway { ... }
@Component class CardPaymentGateway implements PaymentGateway { ... }
```
A `PaymentService` receives `List<PaymentGateway>` from Spring, builds a map by `method()`, and picks one. To add a new method you add a class and change nothing else (Open/Closed). Implementations are fake (they just return success or random failure) since this is a simulation.

### Step 4.2: Pricing rules (Strategy again)

`DiscountRule` interface (early-bird, bulk discount). The booking service applies all rules. Explain how this respects Single Responsibility.

### Step 4.3: Events and notifications (Observer)

When a booking is confirmed, publish a Spring event:
```java
applicationEventPublisher.publishEvent(new BookingConfirmedEvent(bookingId));
```
Listeners (`@TransactionalEventListener(phase = AFTER_COMMIT)`) handle email (just log it) and search-index updates in Phase 5. The booking service knows nothing about email, which is loose coupling.

### Step 4.4: Builder and Factory

- Use a Builder for complex response objects or test data.
- Use a simple Factory for creating notifications by channel (EMAIL, SMS).

### Step 4.5: Draw your LLD

Draw a class diagram (draw.io or Mermaid in the README) covering the entities, services, strategies and events. Practice explaining it in 3 minutes.

### Step 4.6: Self-review checklist for each principle

Write one sentence per SOLID letter in your README pointing to the exact class where you apply it.

### Verify (Phase 4)
- [ ] Adding a new payment method requires zero edits to existing classes.
- [ ] The booking service has no direct dependency on email or search code.
- [ ] A class diagram is in the README.

### Interview angle
"Explain SOLID with an example from your project", "Where did you use Strategy?", "How did you decouple notifications?", "Design BookMyShow" (you have already built the core of it).

---

## Phase 5: Search with Elasticsearch (Weeks 8-9)

**Goal:** fast text and filter search that stays in sync with Postgres.

### Learn first
You already know Elasticsearch. Refresh: mappings, analyzers, `match` vs `term`, `bool` queries, filters, and sorting. For Spring: "spring data elasticsearch ElasticsearchOperations" or the official Elasticsearch Java client.

### Step 5.1: Run Elasticsearch locally

Add to `docker-compose.yml`:
```yaml
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    container_name: booking-es
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    ports:
      - "9200:9200"
    volumes:
      - esdata:/usr/share/elasticsearch/data
```
Add `esdata:` under `volumes:`. Security is off only for local development.

Verify with `curl http://localhost:9200`.

### Step 5.2: Index model

Create an `EventDocument` with: `id`, `name`, `description`, `city`, `venueName`, `startTime`, `status`, `minPrice`. Denormalize on purpose: search documents should contain everything needed to answer a query without joins.

### Step 5.3: Search API

`GET /api/search/events?q=rock&city=Delhi&from=...&to=...&page=0&size=20`

Query logic: `bool` with a `multi_match` on name and description (boost the name), filters on city, status and date range, and sort by relevance then start time.

### Step 5.4: Keep Postgres and Elasticsearch in sync

Postgres is the source of truth. Elasticsearch is a derived copy.

1. **Version 1:** on event create or update, an `@TransactionalEventListener(AFTER_COMMIT)` indexes the event. Weakness: if indexing fails after the commit, the two drift apart.
2. **Add a reindex endpoint** (admin only) that rebuilds the whole index from Postgres. It is your repair tool.
3. **Retry and log** failed indexing.
4. **Discuss, and optionally implement:** the **outbox pattern**. Write an `outbox` row in the same DB transaction as the change; a background worker publishes it to Elasticsearch and marks it done. This removes the dual-write problem.

### Step 5.5: Caching (optional)

Add Redis with `@Cacheable` for the event details endpoint. Learn: cache-aside, TTL, invalidation on update, cache stampede. Measure the response time before and after.

### Verify (Phase 5)
- [ ] Searching by text, city and date works.
- [ ] Creating or updating an event makes it searchable within a second.
- [ ] Reindexing from scratch works.
- [ ] You can explain why search is not done in Postgres, and how consistency is handled.

### Interview angle
"Why Elasticsearch over SQL LIKE?", "How do you keep two datastores consistent?", "What is the outbox pattern?", "What would you cache and how do you invalidate it?"

---

## Phase 6: Security and Testing (Week 10)

**Goal:** protected APIs and a trustworthy test suite.

### Step 6.1: Authentication with JWT

Learn: "spring security jwt authentication stateless", "bcrypt password hashing".

1. `POST /api/auth/register`: validate, hash the password with `BCryptPasswordEncoder`, save.
2. `POST /api/auth/login`: verify the password and return a signed JWT containing `sub` (user id), `role` and `exp`.
3. A filter (or Spring's resource server support) reads the `Authorization: Bearer ...` header and builds the security context.
4. Rules: public: register, login, event search and listing; authenticated: bookings; `ADMIN` only: create or edit events, reindex.
5. Use the authenticated user in the booking service, not a user id from the request body.
6. Keep the JWT secret outside the code (environment variable). Never commit it.

Learn about security basics: why passwords are hashed and not encrypted, what a JWT contains (it is signed, not secret), token expiry, and the 401 vs 403 difference.

### Step 6.2: Testing pyramid

| Level | Tools | What to cover |
|---|---|---|
| Unit | JUnit 5, Mockito | pricing rules, payment strategy, booking logic with mocked repositories |
| Slice | `@WebMvcTest`, `@DataJpaTest` | controller validation and status codes; repository queries |
| Integration | `@SpringBootTest` + **Testcontainers** | real Postgres, the concurrency test, Flyway migrations |

(In Spring Boot 4, test annotations and Testcontainers support live in modularized packages; use IDE auto-import and the Boot reference docs.)

Testcontainers: the test starts a real Postgres in Docker, runs your migrations, and throws it away. This is what makes your CI trustworthy.

Aim: the booking and pricing logic well covered; do not chase 100% on getters and DTOs.

### Step 6.3: API documentation

Add springdoc-openapi to expose Swagger UI. Add short descriptions to the booking endpoint.

### Step 6.4: Logging and observability basics

- Use SLF4J (`log.info`) with meaningful messages and a request id.
- Add Spring Boot Actuator: `/actuator/health`.

### Verify (Phase 6)
- [ ] Anonymous users cannot book; users cannot call admin endpoints (403).
- [ ] Tests run with a single command and pass: `.\gradlew test`.
- [ ] The concurrency test runs against Testcontainers Postgres.

### Interview angle
"How does JWT authentication work?", "How do you store passwords?", "401 vs 403?", "Unit vs integration tests?", "Why Testcontainers over H2?"

---

## Phase 7: Docker and CI/CD (Week 11)

**Goal:** one command to run everything, and a pipeline that tests every push.

### Learn first
"docker image vs container", "Dockerfile multi-stage build spring boot gradle", "docker compose depends_on healthcheck", "GitHub Actions workflow basics".

### Step 7.1: Dockerfile (multi-stage)

```dockerfile
FROM gradle:8-jdk17 AS build
WORKDIR /app
COPY . .
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```
Why two stages: the final image has only the JRE and the jar, not the whole build toolchain. It is smaller and safer. Add a `.dockerignore` (`build/`, `.gradle/`, `.git/`).

Run: `docker build -t booking-service .`

### Step 7.2: Compose the whole stack

Add the app to `docker-compose.yml`, with environment variables instead of hardcoded config:
```yaml
  app:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/booking
      SPRING_DATASOURCE_USERNAME: booking_user
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      TZ: Asia/Kolkata
    ports:
      - "8080:8080"
```
Add a `healthcheck` to the postgres service (`pg_isready -U booking_user -d booking`). Inside Docker the hostname is the service name (`postgres`), not `localhost`; this is the most common beginner mistake. Put secrets in a `.env` file and add it to `.gitignore`.

For the timezone: set `TZ` or `-Duser.timezone=Asia/Kolkata` and remove the code hack, so config does the job.

### Step 7.3: GitHub Actions pipeline

File: `.github/workflows/ci.yml`
```yaml
name: CI
on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
          cache: gradle
      - name: Build and test
        run: ./gradlew build
      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test

  docker:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t booking-service:${{ github.sha }} .
```
Testcontainers works on GitHub's ubuntu runners because Docker is preinstalled.

Next steps once it works: push the image to GitHub Container Registry (`ghcr.io`), add a status badge to your README, protect `main` so PRs must pass CI.

### Step 7.4: Learn the CI/CD vocabulary

- **CI:** every change is built and tested automatically.
- **Continuous Delivery:** every passing build is ready to deploy.
- **Continuous Deployment:** it deploys automatically.
- Also read about Jenkins at a high level (stages, Jenkinsfile), since interviewers often ask. The concepts are the same as your GitHub Actions workflow.

### Verify (Phase 7)
- [ ] `docker compose up` starts app, Postgres and Elasticsearch, and the API works.
- [ ] A push to GitHub triggers the pipeline and it goes green.
- [ ] A deliberately broken test turns the pipeline red (try it once on a branch).
- [ ] No secrets are in the repository.

### Interview angle
"Walk me through your CI/CD pipeline", "Why multi-stage builds?", "How do you manage secrets?", "Difference between an image and a container?", "What is Jenkins?"

---

## Phase 8: HLD, Documentation and Job Hunt (Weeks 12-13)

**Goal:** be able to present this project like a senior engineer, and turn it into interviews.

### Step 8.1: Write the final README

Include: what it does, tech stack, architecture diagram, ER diagram, how to run (`docker compose up`), API overview, a "Design decisions" section (locking choice, outbox, denormalized search), the N+1 and EXPLAIN before/after, and the concurrency test results.

### Step 8.2: HLD thinking

Prepare answers for "scale this to 1 million users":
- Stateless app instances behind a load balancer.
- Postgres read replicas for reads, primary for writes; connection pooling (HikariCP, PgBouncer).
- Redis cache for hot events.
- Queue (Kafka or RabbitMQ) for booking spikes, notifications and indexing.
- Rate limiting and idempotency keys on booking.
- A virtual waiting room for a famous concert's on-sale moment.
- Monitoring: metrics, logs, alerts.
- The hardest problem: a single hot row (`available_quantity` of one popular ticket type). Discuss sharding the inventory into buckets or using a queue to serialize bookings per event.

Draw it, and practice explaining it in 5 minutes.

### Step 8.3: Resume

Example bullets (use only what you actually built, with real numbers from your tests):
- "Built an event ticket booking backend (Java 17, Spring Boot, PostgreSQL, Elasticsearch) preventing overselling under 50 concurrent requests using optimistic and pessimistic locking; verified with Testcontainers."
- "Cut an event listing query from X ms to Y ms with composite indexes and fetch joins (EXPLAIN ANALYZE)."
- "Containerized with Docker and automated build, test and image creation with GitHub Actions."

### Step 8.4: Interview preparation loop

Weekly: 2 mock interviews with me (Java core, Spring, DB, project deep-dive, a design question), and 4 to 5 SQL problems a week. Keep a "questions I missed" file and review it.

Core Java topics to revise alongside: collections internals (HashMap), `equals/hashCode`, immutability, streams, `Optional`, exceptions, JVM memory and garbage collection basics, multithreading (`synchronized`, `volatile`, `ExecutorService`, `CompletableFuture`), Java 8 to 17 features (records, sealed classes, text blocks).

Spring topics: IoC and DI, bean lifecycle and scopes, auto-configuration, `@Transactional` internals, AOP basics, exception handling, profiles, actuator.

### Step 8.5: Start applying (begin around Phase 5)

- Update LinkedIn and Naukri; put the GitHub link at the top of the resume.
- Apply to 5 to 10 roles a week; do not wait to "feel ready".
- After each interview, write down every question you could not answer and add it to the study list.
- Be ready to explain your career gaps honestly and briefly: what you worked on (Scala, ELK, Elasticsearch), and what you did to grow (this project, your Java projects since 2025).

---

## Troubleshooting Quick Reference

| Symptom | Likely cause | Fix |
|---|---|---|
| `invalid value for parameter "TimeZone": "Asia/Calcutta"` | Old timezone name | Use `Asia/Kolkata` (JVM setting) |
| `Unsupported Database: PostgreSQL 16` | Missing Flyway module | Add `flyway-database-postgresql` |
| `Schema-validation: missing table/column` | Entity and migration disagree | Fix the entity or add a new migration |
| `Migration checksum mismatch` | Edited an applied migration | Never edit; add a new `V` file (dev only: reset the DB volume) |
| `Connection refused` to DB in Docker | Using `localhost` inside a container | Use the service name (`postgres`) |
| `LazyInitializationException` | Accessing a lazy relation outside a transaction | Fetch join or map to DTOs inside the service |
| `@Transactional` has no effect | Self-invocation or private method | Call through another bean; make the method public |
| Port already in use | Another process or container | `docker ps`; stop it or change the port |
| `docker compose down -v` deleted data | `-v` removes volumes | Use plain `down` unless you want a reset |

## Learning Log Template (copy into your notes)

```
Date:
What I built:
What I learned (one concept, in my own words):
What confused me:
Question to ask:
Tomorrow:
```

## Definition of Done (whole project)

- [ ] All phases verified, with checkboxes ticked in `PROJECT_PLAN.md`
- [ ] README with diagrams and measured results
- [ ] CI is green with a badge
- [ ] You can explain every table, query and class from memory
- [ ] You have done at least 3 mock interviews on this project
