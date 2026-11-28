# WEEK 4 — RELATIONAL DATA MODELING

## Session Goal

- Understand how relational data is modeled.
- Connect business requirements to PostgreSQL tables and TypeORM entities.
- Identify common ORM, transaction, migration, and performance concerns.
- Compare PostgreSQL application data with MongoDB operational logging.

## 1. Database Selection

### PostgreSQL

- Users, products, orders, order items, and payments.
- Relationships and foreign keys.
- Constraints and transactions.
- SQL joins, filtering, grouping, and reporting.

### MongoDB

- Request logs and service execution logs.
- Error events and timing data.
- Variable event-specific fields.
- Logs grouped by timestamp, level, request ID, or service.

### Decision Points

- Model the data before choosing a database.
- Consider relationships and access patterns.
- Consider consistency requirements.
- Design schemas and indexes deliberately.

## 2. Relational Data Modeling

### Core Entities

- User
- Order
- Product
- OrderItem =came along r/ship  oi deleted

### Relationships

- One user can have many orders.
- One order can have many order items.
- Each order item references one product.
- A product can appear in many order items.

### Why OrderItem?

- Resolves the Order-to-Product many-to-many relationship.
- Stores relationship-specific data such as quantity and unit price.
- Preserves the purchase price for historical records.

### Keys and Constraints

- Primary key: uniquely identifies a row.
- Foreign key: connects related records.
- NOT NULL: requires a value.
- UNIQUE: prevents duplicate values.
- CHECK: validates allowed values.

## 3. NestJS and TypeORM

### Application Layers

- Controller: HTTP concerns and request handling.
- Service: business rules and operation coordination.
- Repository: entity persistence and retrieval.
- Database: storage, constraints, SQL, and transactions.

### Entity Concepts

- Entity class maps to a table.
- Entity property maps to a column.
- Relation decorators map relationships.
- Many-to-One is usually the owning side.
- One-to-Many is the inverse side.

### DTO and Entity

- DTO: API input or output shape.
- Entity: database mapping.
- Validate input explicitly.
- Do not expose or accept unmanaged fields.

## 4. Database Constraints

### Protect Data Integrity

- Primary and foreign keys.
- UNIQUE constraints.
- NOT NULL constraints.
- CHECK constraints.
- Application validation and database constraints work together.

### Discuss

- How constraints prevent duplicate emails.
- Which rules belong in the application.
- Which rules must exist in the database.

## 5. Migrations

### Migration Responsibilities

- Record schema changes in version control.
- Provide forward and rollback behavior.
- Handle existing data and defaults.
- Consider backward compatibility.
- Coordinate migration and deployment.

### Production Rules

- Avoid synchronize mode in production.
- Review migrations before execution.
- Plan large or breaking changes gradually.

## 6. Querying and Performance

### QueryBuilder

- Use for controlled joins and complex filters.
- Use for ordering and pagination.
- Parameterize values.

### Indexes

- Improve matching query patterns.
- Use storage and affect write performance.
- Design indexes from actual query patterns.
- Inspect query plans.

### Relation Loading

- Avoid eager loading by default.
- Load only relationships required by the operation.
- Explicitly join when related data is needed.

## 7. Cascading

### ORM Cascades

- Control inserts and updates.
- Understand remove and orphan behavior.
- Prefer specific cascade operations over cascading all operations.
- Keep independently managed entities, such as Product, explicit.

### Database Cascades

- ON DELETE is enforced by PostgreSQL.
- Applies independently of TypeORM.
- Choose CASCADE or RESTRICT deliberately.
- Consider soft deletion and historical records.

## 8. N+1 Queries

### Recognition

- One query loads parent records.
- Additional queries load related records individually.
- Query count grows with the number of parents.

### Avoidance

- Use joins for appropriate relation loads.
- Batch related IDs with WHERE IN.
- Add query logging in development.
- Measure query counts and response time.
- Use EXPLAIN ANALYZE for slow queries.



## 10. MongoDB Logging

### Log Structure

- Timestamp
- Level
- Request ID
- Service
- Operation
- Duration
- Status
- Relevant error details

### Logging Guidelines

- Keep field names consistent.
- Make logs searchable.
- Define retention periods.
- Exclude passwords, tokens, secrets, and unnecessary personal data.
- Use TTL indexes for automatic log expiry.

### Logs vs. Audit Records

- Operational logs explain system activity.
- Audit records preserve durable business events.
- Do not rely on short-lived logs as the only record of important changes.

## 11. Cross-Database Behavior

- PostgreSQL is the source of truth for business records.
- MongoDB is suitable for operational logs.
- A PostgreSQL transaction does not make MongoDB writes atomic.
- A failed log write should not normally undo a successful business operation.
- Mandatory audit writes require deliberate consistency guarantees.

## 12. Codebase Walkthrough

### Trace One Write Operation

1. DTO
2. Controller
3. Service
4. Entities and relationships
5. Repositories and SQL
6. Constraints and migrations
7. MongoDB logging
8. Response and failure handling

### Questions to Follow

- Which entities are involved?
- Which fields are client-controlled?
- Which operations are transactional?
- Which relations are eager or cascaded?
- How many database queries run?
- What happens if one write fails?

### Trace One Read Operation

- Query shape and joins.
- Relation loading.
- Filtering and pagination.
- Index use and query efficiency.

## 13. Key Engineering Principles

- Model the business first.
- Understand SQL beneath the ORM.
- Protect integrity at both application and database levels.
- Keep HTTP, business logic, and data access separated.
- Use transactions deliberately.
- Manage schema changes through migrations.
- Avoid unnecessary eager loading and N+1 queries.
- Design cascades and deletes explicitly.
- Log useful events without exposing sensitive data.
- Test constraints, migrations, transactions, failures, and query behavior.

## 14. Session Checklist

- [ ] Understand the Order, Product, and OrderItem model.
- [ ] Identify primary and foreign keys.
- [ ] Trace one NestJS request through the codebase.
- [ ] Explain TypeORM entity and repository behavior.
- [ ] Identify one eager-load or cascade risk.
- [ ] Identify one N+1 risk.
- [ ] Explain one migration change.
- [ ] Explain MongoDB logging and retention.
- [ ] Review PostgreSQL versus MongoDB responsibility.
