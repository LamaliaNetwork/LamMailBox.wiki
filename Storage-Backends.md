# Storage Backends

LamMailBox supports two storage backends: YAML and SQLite. Choose the backend that best fits your server's needs.

## Comparison

| Backend | Best For | Performance | Editing |
|---------|----------|-------------|---------|
| **YAML** | Small servers | Good for < 1000 mails | Easy manual editing |
| **SQLite** | High-volume servers | Optimized for 1000+ mails | Database tools required |

## Configuration

Storage type is set in `storage.yml`:

```yaml
storage:
  type: sqlite  # or yaml
```

## YAML Backend

### Pros
- Human-readable format
- Easy to edit manually
- Good for debugging
- Simple backup (copy file)

### Cons
- Slower with large datasets
- Memory usage increases with mail volume
- Sequential file I/O

### File Location
`plugins/LamMailBox/database.yml`

## SQLite Backend

### Pros
- Excellent performance at scale
- Efficient querying and indexing
- Low memory footprint
- Optimized for concurrent access

### Cons
- Requires database knowledge for manual editing
- Not human-readable

### File Location
`plugins/LamMailBox/mailbox.db` (hardcoded, not configurable)

## Migration

Safely transfer data between backends using the `/lmbmigrate` command.

### Command Usage

```bash
/lmbmigrate <source> <target>

# Examples:
/lmbmigrate yaml sqlite    # Move from YAML to SQLite
/lmbmigrate sqlite yaml    # Move from SQLite to YAML
```

### Safety Features

- **Target validation**: Prevents migration when target storage contains existing data
- **Tab completion**: Shows available storage types (`yaml`, `sqlite`)
- **Source exclusion**: Tab completion excludes source type from target suggestions
- **Data integrity**: All or nothing transfer (atomic operation)

### Tab Completion Examples

```bash
/lmbmigrate <TAB>          # Shows: yaml, sqlite
/lmbmigrate yaml <TAB>     # Shows: sqlite (excludes source)
/lmbmigrate sqlite <TAB>   # Shows: yaml (excludes source)
```

### Migration Process

1. **Backup**: Always backup your data before migration
2. **Stop**: Ensure no active mail operations during migration
3. **Verify**: Check that target storage is empty
4. **Execute**: Run `/lmbmigrate <source> <target>`
5. **Update**: Change `storage.type` in `storage.yml`
6. **Reload**: Run `/lmbreload` or restart server
7. **Verify**: Check that all mail transferred correctly

### Best Practices

- **Test first**: Try migration on a test server with copied data
- **Backup everything**: Keep backups of both storage types
- **Off-peak hours**: Migrate during low-traffic periods
- **Announce downtime**: Inform players before migration
- **Verify counts**: Compare mail counts before and after

## Switching Backends

### YAML → SQLite

Recommended when:
- Server has grown to 1000+ mails
- Experiencing performance issues
- Need better query performance

Steps:
1. Set `storage.type: yaml` in `storage.yml` (current state)
2. Ensure SQLite database is empty or delete `mailbox.db`
3. Run `/lmbmigrate yaml sqlite`
4. Change `storage.type: sqlite` in `storage.yml`
5. Run `/lmbreload`

### SQLite → YAML

Recommended when:
- Downgrading server size
- Need manual editing capabilities
- Troubleshooting issues

Steps:
1. Set `storage.type: sqlite` in `storage.yml` (current state)
2. Delete or backup existing `mailbox.yml`
3. Run `/lmbmigrate sqlite yaml`
4. Change `storage.type: yaml` in `storage.yml`
5. Run `/lmbreload`

## Performance Recommendations

### < 500 Mails
Either backend works well. YAML offers easier manual editing.

### 500-1000 Mails
SQLite recommended for better performance, but YAML still viable.

### 1000+ Mails
SQLite strongly recommended. YAML will cause noticeable performance degradation.

### 5000+ Mails
SQLite required. YAML will cause significant lag and memory issues.

## Troubleshooting

### Migration Failed
- Check server logs for errors
- Verify target storage is empty
- Ensure sufficient disk space
- Confirm file permissions

### Data Not Showing
- Verify `storage.type` matches actual backend
- Check file exists (`mailbox.yml` or `mailbox.db`)
- Run `/lmbreload` to refresh
- Review server logs for errors

### Performance Issues
- Check mail count (use appropriate backend)
- Consider migrating to SQLite if using YAML with high volume
- Monitor server resources (CPU, memory, disk I/O)
