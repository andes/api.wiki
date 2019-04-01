# Consulta administrativas

#### Indices

Consultar en Mongo si una creación de indices sigue en proceso.

REF: https://docs.mongodb.com/manual/reference/method/db.currentOp/#active-indexing-operations

```javascript
db.currentOp(
    {
      $or: [
        { op: "command", "query.createIndexes": { $exists: true } },
        { op: "none", ns: /\.system\.indexes\b/ }
      ]
    }
)
```