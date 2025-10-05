# pgmigrate

Simple shell script to migrate PostgreSQL databases between any PostgreSQL-compatible hosts using `pg_dump` and `pg_restore`.

Works with: **PostgreSQL**, **Neon**, **Supabase**, **AWS RDS**, **Google Cloud SQL**, **Azure Database**, **DigitalOcean**, **Heroku**, and any other PostgreSQL-compatible database.

## Features

- ✅ Zero dependencies (just PostgreSQL client tools)
- ✅ Works with any PostgreSQL-compatible database
- ✅ Optional clean mode (wipe destination before migration)
- ✅ Progress output during migration
- ✅ Automatic schema detection and cleanup
- ✅ Safe defaults (`--no-owner`, `--no-acl`)

## Installation

### macOS (Homebrew)

```bash
# Install PostgreSQL client tools
brew install postgresql

# Download the script
curl -O https://raw.githubusercontent.com/wiiiimm/postgres-migrate-sh/main/pgmigrate
chmod +x pgmigrate

# Move to PATH (optional)
sudo mv pgmigrate /usr/local/bin/
```

### Linux (Debian/Ubuntu)

```bash
# Install PostgreSQL client tools
sudo apt-get update
sudo apt-get install postgresql-client

# Download the script
curl -O https://raw.githubusercontent.com/wiiiimm/postgres-migrate-sh/main/pgmigrate
chmod +x pgmigrate
```

### Linux (RHEL/CentOS)

```bash
# Install PostgreSQL client tools
sudo yum install postgresql

# Download the script
curl -O https://raw.githubusercontent.com/wiiiimm/postgres-migrate-sh/main/pgmigrate
chmod +x pgmigrate
```

## Usage

### Basic Migration

Migrate from source to destination (merges with existing data):

```bash
./pgmigrate 'postgresql://user:pass@source.host/db' 'postgresql://user:pass@dest.host/db'
```

### Clean Migration

Wipe destination database first, then migrate:

```bash
./pgmigrate 'postgresql://user:pass@source.host/db' 'postgresql://user:pass@dest.host/db' --clean
```

### Connection URL Format

```
postgresql://username:password@hostname:port/database
postgresql://username:password@hostname/database  (port defaults to 5432)
```

### Examples

**Neon to Neon:**
```bash
./pgmigrate \
  'postgresql://user:pass@ep-source-123.aws.neon.tech/mydb' \
  'postgresql://user:pass@ep-dest-456.aws.neon.tech/mydb' \
  --clean
```

**Supabase to Neon:**
```bash
./pgmigrate \
  'postgresql://postgres:pass@db.abc.supabase.co:5432/postgres' \
  'postgresql://user:pass@ep-dest-456.aws.neon.tech/mydb'
```

**Local to RDS:**
```bash
./pgmigrate \
  'postgresql://localhost/mydb' \
  'postgresql://user:pass@mydb.abc.us-east-1.rds.amazonaws.com/mydb'
```

## What Gets Migrated

- ✅ Database schemas
- ✅ Tables and data
- ✅ Views
- ✅ Functions
- ✅ Triggers
- ✅ Sequences
- ✅ Indexes
- ✅ Constraints

## What Doesn't Get Migrated

- ❌ Database roles/users (uses `--no-owner`)
- ❌ Permissions/grants (uses `--no-acl`)
- ❌ Tablespaces
- ❌ Server configuration
- ❌ Extensions (may need manual installation)

## Options

| Option | Description |
|--------|-------------|
| `--clean` | Drop all non-system schemas before migration (⚠️ destructive) |
| `-h, --help` | Show help message |

## How It Works

1. **Dump**: Uses `pg_dump -Fc` to create a compressed backup of the source database
2. **Restore**: Pipes the backup to `pg_restore` which restores to the destination
3. **Flags**: Uses `--no-owner` and `--no-acl` to ensure compatibility across different database hosts

The `-Fc` flag creates a custom-format archive that:
- Is compressed (smaller transfer size)
- Supports parallel restore (faster)
- Allows selective restoration

## Troubleshooting

### "pg_dump: command not found"

Install PostgreSQL client tools:
- macOS: `brew install postgresql`
- Ubuntu: `sudo apt-get install postgresql-client`
- RHEL: `sudo yum install postgresql`

### "connection timeout" or "could not connect"

- Check that the source/destination databases are running
- Verify connection URLs are correct
- Check firewall/network settings
- For cloud databases (Neon, Supabase), ensure compute is not suspended

### "ERROR: relation already exists"

The destination database has existing tables. Use `--clean` to wipe it first:
```bash
./pgmigrate 'source_url' 'dest_url' --clean
```

### "ERROR: extension does not exist"

Some extensions need to be installed manually on the destination:
```sql
-- Connect to destination database
psql 'dest_url'

-- Install required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
```

### Large databases are slow

For very large databases (>10GB), consider:
- Using `--jobs` flag with `pg_restore` (requires modification)
- Dumping to file first, then restoring: `pg_dump -Fc source > dump.backup && pg_restore -d dest dump.backup`
- Using logical replication for minimal downtime

## Advanced Usage

### Dump to file, restore later

```bash
# Dump source to file
pg_dump -Fc -v -d 'source_url' > backup.dump

# Restore from file
pg_restore -v -d 'dest_url' --no-owner --no-acl backup.dump
```

### Migrate specific tables only

```bash
pg_dump -Fc -v -t table1 -t table2 -d 'source_url' | \
pg_restore -v -d 'dest_url' --no-owner --no-acl
```

### Exclude specific tables

```bash
pg_dump -Fc -v -T logs -T temp_data -d 'source_url' | \
pg_restore -v -d 'dest_url' --no-owner --no-acl
```

## FAQ

**Q: Does this work with non-PostgreSQL databases?**
A: No, this only works with PostgreSQL and PostgreSQL-compatible databases (like Neon, Supabase). For other databases (MySQL, MongoDB, etc.), use their native tools.

**Q: Will this migrate users and permissions?**
A: No, the script uses `--no-owner` and `--no-acl` flags to skip ownership and permissions. This ensures compatibility across different hosts where user names may differ.

**Q: Can I migrate between different PostgreSQL versions?**
A: Yes, but test thoroughly. `pg_dump` is usually forward-compatible. Migrating from newer to older versions may have issues.

**Q: Is this safe for production?**
A: The script is safe for the *source* (read-only). For *destination*, use `--clean` carefully as it deletes all data. Always test migrations on non-production data first.

**Q: How long does migration take?**
A: Depends on database size and network speed. Roughly:
- Small (<100MB): seconds to minutes
- Medium (100MB-1GB): minutes to tens of minutes
- Large (1GB-10GB): tens of minutes to hours
- Very large (>10GB): hours

## License

MIT

## Contributing

Issues and pull requests welcome at: https://github.com/wiiiimm/postgres-migrate-sh

## Author

William Li ([@wiiiimm](https://github.com/wiiiimm))
