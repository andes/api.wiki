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