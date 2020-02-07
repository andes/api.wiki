# Importar Extensiones a SnowStorm

## Extension Neuquen

### [Crear CodeSystem](http://localhost:8080/swagger-ui.html#!/Code_Systems/createCodeSystemUsingPOST)

Crear un code systems nuevo, remplazando la fecha por la correspondiente

```json
{
  "branchPath": "MAIN/SNOMEDCT-ES/NEUQUEN-2020-02-07",
  "shortName": "NEUQUEN-2020-02-07"
}
```

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{
  "branchPath": "MAIN/SNOMEDCT-ES/NEUQUEN-2020-02-07",
"shortName": "NEUQUEN-2020-02-07"
 
}' 'http://localhost:8080/codesystems'
```
(*) reemplazar el dominio por el correspondeiente

### [Crear Importer](http://localhost:8080/swagger-ui.html#!/Import/createImportJobUsingPOST)

```json
{
  "branchPath": "MAIN/SNOMEDCT-ES/NEUQUEN-2020-02-07",
  "createCodeSystemVersion": true,
  "type": "SNAPSHOT"
}
```

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{
  "branchPath": "MAIN/SNOMEDCT-ES/NEUQUEN-2020-02-07",
  "createCodeSystemVersion": true,
  "type": "SNAPSHOT"
}' 'http://localhost:8080/imports'
```

Al ejecutar el `curl`, en el __Response Headers__ exactamente en __Location__ aparece el ID del importer:

```
{
  "cache-control": "no-cache, no-store, max-age=0, must-revalidate",
  "content-length": "0",
  "date": "Fri, 07 Feb 2020 13:10:46 GMT",
  "expires": "0",
  "location": "http://localhost:8080/imports/c941f9c5-d752-492b-bb32-5f90c2d3cfd3",
  "pragma": "no-cache",
  "x-content-type-options": "nosniff",
  "x-frame-options": "DENY",
  "x-xss-protection": "1; mode=block",
  "content-type": null
}
```

### [Correr el Importer](http://localhost:8080/swagger-ui.html#!/Import/uploadImportRf2ArchiveUsingPOST)

Con el archivo y el ID ejecutar:

```
curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: application/json' 'http://localhost:8080/imports/4637b2ce-3097-4332-9f52-29efa438d923/archive'
```

###

Probar el nuevo release en Test, Demo, Prod.


## Agregar ReferenceSet

No hay que crear nuevos CodeSystem, directamente crear un importe sobre la rama correspondiente. 
