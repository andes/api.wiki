# Gestor de usuarios

Buscar usuarios por permisos en un organización (opcional).

```javascript
const permiso = /permiso-a-buscar/;
const organizacionID = '57e9670e52df311059bc8964';

const pipeline = [ 
    { 
        $match:  {
            'organizaciones.permisos': permiso
        } 
    },
    { 
        $unwind: '$organizaciones' 
    },
    { 
        $match: {   
            'organizaciones.permisos': permiso, 
            'organizaciones._id': ObjectId(organizacionID) 
        }        
    }
];

```

# Agregar HUDS

```
var users = db.getCollection('authUsers').find({ 'organizaciones.permisos': /rup:tipoPrestacion:/ }).toArray();
var profesionales = db.getCollection('profesional').find({ 'documento': { $in: users.map(u => String(u.usuario)) } } ).toArray();
users = users.filter(u => profesionales.find(p => p.documento === String(u.usuario) ))

var save = false;
users.forEach( u => {
    u.organizaciones.forEach(o => {
       if (o.permisos.filter( p => p.contains('rup:tipoPrestacion:')).length
          && o.permisos.indexOf('huds:visualizacionHuds') < 0)  {
                o.permisos.push('huds:visualizacionHuds');
                save = true;
       }         
    });
    
    if (save) {
        db.getCollection('authUsers').update({ "_id":u._id }, u, { upsert:true });
    }
    save = false;
});
```