# Gestor de usuarios

Buscar usuarios por permisos en un organización(opcional).

```javascript
const permiso = /permiso-a-buscar/;
const organizacionID = '57e9670e52df311059bc8964';
db.getCollection('authUsers').aggregate([ 
	{ 
        $match:  {
            'organizaciones.permisos': permiso
        } 
    } ,
	{ 
        $unwind: '$organizaciones' 
        },
	{ 
        $match: {   
            'organizaciones.permisos': permiso , 
            'organizaciones._id': ObjectId(organizacionID) 
        }        
    }
]);
```