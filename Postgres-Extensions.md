You may need to install some postgres extensions.

Run these queries on the `postgres` database:

```sql
CREATE EXTENSION pgcrypto
    SCHEMA public;
CREATE EXTENSION pg_trgm
    SCHEMA public;
```