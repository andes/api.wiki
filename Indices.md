db.getCollection("agenda").createIndex({
    "organizacion._id" : 1,
    "tipoPrestaciones.conceptId" : 1,
    "horaInicio" : 1
}, {background: true });

db.getCollection("agenda").createIndex({
	horaInicio: 1
	bloques.restantesMobile: 1
	bloques.restantesProgramados: 1
}, {background: true, name: 'agendas-disponibles', partialFilterExpression: { estado: 'publicada', dinamica: false }})


db.getCollection("prestaciones").createIndex({
    'solicitud.ambitoOrigen': 1,
    'solicitud.tipoPrestacion.conceptId': 1,
    'ejecucion.registros.valor.informeIngreso.fechaIngreso': 1,
    'solicitud.organizacion.id': 1,
}, { name:'LISTADO-INTERNACIONES', sparce: true, background: true });

db.getCollection("prestaciones").createIndex({
	solicitud.organizacionOrigen.id: 1
	solicitud.profesionalOrigen.id: 1
}, {background: true, name: 'TOP-PROFESIONAL', partialFilterExpression: { inicio: 'top' }})

db.getCollection("profe").createIndex({
    "dni": 1,
    "version": 1
}, {background: true})

db.getCollection("profe").createIndex({
    "dni": 1,
    "version": 1
}, {background: true})


db.getCollection("profesionalMeta").createIndex({
    "tipoPrestacion.conceptId": 1,
    "organizacion.id": 1,
    "profesional.id": 1
}, {background: true}

db.getCollection("authUsers").createIndex({
    "organizaciones._id": 1,
    "usuario": 1
}, {background: true});

db.getCollection("sendMessageCache").createIndex({
    "status": 1,
    "scheduledAt": 1
}, {background: true});

db.getCollection("authUsers").createIndex({
    "usuario": 1,  "organizaciones._id": 1,}, {background: true})

db.getCollection("reglas").createIndex({
    "origen.organizacion.id": 1,
    "origen.prestaciones.prestacion.conceptId": 1	
    "destino.prestacion.conceptId": 1,
    "destino.organizacion.id": 1}, {background: true, name: 'raglas-top'})

db.getCollection("pacienteApp").createIndex({
    "pacientes.id": 1
}, {background: true});

db.getCollection("pacienteApp").createIndex({
    "email": 1
}, {background: true});

db.getCollection("pacienteApp").createIndex({
    "profesionalId": 1
}, {background: true});


Eliminados
createdAt_1_estados.0.tipo_1_solicitud.organizacion.id_1_solicitud.tipoPrestacionOrigen.id_1
paciente.obraSocial.codigoPuco_1
solicitud.historial.profesional.domicilios.geoReferencia_2d
solicitud.historial.organizacion.edificio.direccion.geoReferencia_2d
solicitud.historial.organizacion.direccion.geoReferencia_2d
solicitud.historial.turno.diagnostico.codificaciones.codificacionAuditoria.codigo_1
solicitud.historial.turno.diagnostico.codificaciones.codificacionProfesional.cie10.codigo_1
solicitud.auditoria.auditor.domicilios.geoReferencia_2d
solicitud.auditoria.auditor.direccion.geoReferencia_2d
coleccion paciente: financiador.codigoPuco_1 y direccion.geoReferencia_2d

Agendas
bloques.turnos.diagnostico.codificaciones.codificacionProfesional.cie10.codigo_1
bloques.turnos.diagnostico.codificaciones.codificacionAuditoria.codigo_1
sobreturnos.diagnostico.codificaciones.codificacionProfesional.cie10.codigo_1
sobreturnos.diagnostico.codificaciones.codificacionAuditoria.codigo_1
otroEspacioFisico.direccion.geoReferencia_2d