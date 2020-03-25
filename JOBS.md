# ANDES JOBS

## chequearRegexJob:
**Periodicidad:** Cada hora, 20' 30'' (deshabilitado)

**Acción:** Corrije los errores con SISA, y si no puede los deja como temporales en la bd de temporales.






## roboSenderJob:
**Periodicidad:** cada 30''

**Acción:** Busca en la colección sendMessageCache mensajes en estado pendiente (pending), e intenta realizar el envío de los mismos, sea mail o sms. Por cada intento fallido incrementa el contador de intentos (tries). Si supera los 5 intentos de envío, se actualiza el estado a error. Si el envío es exitoso, se actualiza el estado a success.


## mpiCorrectorJob:
**Periodicidad:** Cada 30'

**Acción:** Corrije nombre y apellido de los pacientes reportados con errores durante el escaneo del código QR del dn.


## mpiUpdaterJob
**Periodicidad:** Cada hora, minuto 10 (deshabilitado)

**Acción:** Inserta pacientes validados en MPI y los borra de ANDES


## farmaciasJob
**Periodicidad:** Todos los días a las 03:00 a.m.

**Acción:** Consulta a la api de sistema de farmacias datos de farmacias de turno, con los mismos resetea las colecciones de farmacias de turnos en andes (farmaciasLocalidades y farmaciasTurnos). 


## actualizarAgendasJob
**Periodicidad:** Todos los días a las 22:00 hs.

**Acción:** Actualiza las cantidades de turnos restantes de la agenda antes de su fecha de inicio
 ctualiza los estados de las agendas que se ejecutaron el día anterior a Pendiente Asistencia, Pendiente Auditoría según corresponda. se ejecuta una vez al día por el scheduler.


## actualizarTurnosDelDiaJob
**Periodicidad:** Todos los días a las 00:30 hs.

**Acción:** Llegado el día de ejecucion de la agenda, los turnos restantesProgramados pasan a restantesDelDia.


## pecasConsolidadoJob
**Periodicidad:** Todos los días a las 3:00 a.m.

**Acción:** Actualiza la tabla pecas_consolidado de la BD Andes.


## verificaMatriculasGrado
**Periodicidad:** Todos los días a las 5:00 a.m.

**Acción:** Función que controla los vencimientos de la matriculas y de ser necesario envia sms y email avisando al profesional.


## censoMensualJob
**Periodicidad:** Todos los días a las 11:00 p.m.

**Acción:** Actualiza censos de efectores.


## actualizarTurnosMobile
**Periodicidad:** Todos los días a las 12:00 a.m.

**Acción:** El dia anterior a la ejecución de la agenda (a las 12 del mediodía), los turnos restantes mobile se setean a 0.


## fueraDeAgendaJob
**Periodicidad:** Todos los dias, Cada hora entra 1:00 y 19:00hs.

**Acción:** Actualiza la tabla fuera_de_agenda de la BD Andes.

