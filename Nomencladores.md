# Nomenclador

Listado de prestaciones y código de nomenclador en recupero financiero y sumar. 

```javascript
db.getCollection('conceptoTurneable').aggregate([
    {
        $lookup:
        {
            from: 'configuracionPrestacion',
            localField: 'conceptId',
            foreignField: 'snomed.conceptId',
            as: 'config'
        }
    },
    {
        $addFields: {
            config: { $arrayElemAt: ['$config', 0] }
        }
    }

    , {

        $project: {
            _id: 0,
            conceptId: 1,
            fsn: 1,
            'recupero_nomenclador': '$config.nomencladorRecuperoFinanciero',
            'sumar_id': '$config.nomencladorSUMAR.id',
            'sumar_codigo': '$config.nomencladorSUMAR.codigo'
        }

    }
]).toArray()
```
