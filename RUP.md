# RUP

#### Filtrar por último estado.

Filtrar por el último estado de una prestación (ej: `validada`).

```javascript
const pipeline = [
    {
        $match: ....
    },
    {
        $addFields: {
            lastState: { $arrayElemAt: ['$estados', -1] },
        }
    },
    {
        $match: {
            lastState: 'validada'
        }
    }
]
```

#### Consulta de Otoemisiones

```
db.getCollection('prestaciones').aggregate([
    {
        $match: {
            'solicitud.tipoPrestacion.conceptId': '2091000013100',
            'solicitud.organizacion.id': ObjectId("57e9670e52df311059bc8964"),
            'estados': {
                $elemMatch: {
                    'tipo': 'ejecucion',
                    'createdAt': {
                        $gt: ISODate("2018-08-01T00:27:35.658Z"),
                        $lt: ISODate("2019-05-31T23:27:35.658Z"),
                    }
                }
            }
        }
    },
    {

        $facet: {
            total: [{ $count: 'paciente' }],
            porPaciente: [
                { $group: { _id: '$paciente.id', paciente: { $first: '$paciente' } } },
                { $count: 'paciente' }

            ]
        }
    }
])
```

