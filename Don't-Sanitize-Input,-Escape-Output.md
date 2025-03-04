From this [article](https://benhoyt.com/writings/dont-sanitize-do-escape/), simplified by Co-Pilot.

"Don't sanitize input, escape output" is a security principle in web development. Let me break it down:

### Input Sanitization vs Output Escaping

1. **Don't Sanitize Input**
   - Store raw data as received (but validate it!)
   - Sanitizing input can lose information or change data meaning
   - Example of what NOT to do:
   ```go
   // Bad: Sanitizing input
   userInput = strings.ReplaceAll(userInput, "<", "&lt;")
   db.Save(userInput) // Now original data is lost
   ```

2. **Escape Output**
   - Escape data when displaying/using it in different contexts
   - Different contexts need different escaping
   - Example of correct approach:
   ```go
   // Good: Escaping output based on context
   // For HTML
   template.HTMLEscape(writer, []byte(userData))
   
   // For SQL queries
   sql.QueryContext(ctx, "SELECT * FROM users WHERE id = $1", userID) // Use parameterized queries
   
   // For JavaScript
   template.JSEscape(userData)
   ```

### Why This Approach?

1. **Data Integrity**
   - Raw data preservation
   - Maintains original meaning
   - Allows multiple uses of same data

2. **Context-Appropriate Security**
   - HTML needs HTML escaping
   - SQL needs parameterized queries
   - JavaScript needs JS escaping

### Example in PostgreSQL Context:
```sql
-- Bad: Sanitizing input
INSERT INTO users (name) VALUES (REPLACE(@userInput, "'", "''"));

-- Good: Using parameterized queries
INSERT INTO users (name) VALUES ($1);  -- Let the driver handle escaping
```

This principle helps prevent both data corruption and security vulnerabilities while maintaining flexibility in how data can be used.