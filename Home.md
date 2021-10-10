Welcome to the decodb wiki!

# Usage
```ts
  // use any Connector
  const connector = new DenoDB.MySQLConnector({
    ...
  });
  const db = new DenoDB.Database(connector);

  // This is where the magic happens
  await setupDatabase(db, {
    models: [Article, Comment, User],
  });

  // sync the DB (optional)
  await db.sync({ drop: true });
```
