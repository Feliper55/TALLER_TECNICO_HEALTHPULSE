PASO 3
1. Modularidad: Separación del Monitoreo
Si el módulo de Monitoreo_de_Signos crece, separarlo es sencillo porque está desacoplado. Solo depende de la tabla `Pacientes`
mediante un ID. Podríamos mover esta tabla a una base de datos especializada en series temporales (como InfluxDB)y el resto del
sistema seguiría funcionando sin cambios estructurales, solo ajustando la conexión en la capa de aplicación.

3. Acoplamiento: El Punto Central
La tabla `Pacientes` es el "corazón" o punto central del sistema. Casi todas las entidades (Citas, Monitoreo) dependen de ella. 
Riesgo:Si esta tabla sufre un cambio profundo (como cambiar el tipo de dato de su Llave Primaria).

3. Cohesión: Diagnóstico en Historia Clínica vs. Cita
Es un error de diseño poner el diagnóstico en la tabla `Cita` porque:
Responsabilidad Única:La cita es un evento administrativo (agendar espacio/tiempo). El diagnóstico es un registro clínico legal.
Flexibilidad: Una cita puede cancelarse o reprogramarse, pero una historia clínica debe ser inalterable y auditable.
Separarlas permite que el área administrativa y el área médica trabajen de forma independiente (Alta Cohesión).
