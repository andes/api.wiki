# CITAS


#### Listar turnos y sobreturnos

Este aggregate une previamente los turnos y sobreturnos para que sean considerados de forma igual. Cambia el tipo de turno a los sobreturnos para identificarlos.
Rellenar los stages `$match` como sean necesarios.

```javascript
const pipeline = [
    { 
        $match: ...
    },
    { 
        $addFields: { 
            'sobreturnos.tipoTurno': 'sobreturno' 
        } 
    },
    { 
        $addFields: { 
            _sobreturnos: [{ turnos: '$sobreturnos' }] 
        } 
    },
    { 
        $addFields: { 
            bloques: { $concatArrays: ['$_sobreturnos', '$bloques'] } 
        } 
    },
    { $unwind: '$bloques' },
    { $unwind: '$bloques.turnos' },
    { 
        $match: ...
    },
];
```