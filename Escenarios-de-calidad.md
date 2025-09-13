**Escenario 1:** Atributo de Escalabilidad y Rendimiento

**Fuente de Estímulo:** Llega el primer día de pago de impuestos.

**Estímulo:** 4000 usuarios concurrentes intentan acceder a la plataforma a la misma hora.

**Artefacto:** El servidor de aplicaciones y la base de datos.

**Entorno:** Modo de operación normal bajo carga máxima.

**Respuesta:** La página se siente tan rápida como un día normal. No se traba ni se cae. Por detrás, el sistema automáticamente activa servidores

**Medida de Respuesta:** La página responde en menos de 2 segundos

**Escenario 2:** Atributo de Disponibilidad

**Fuente de Estímulo:** Un administrador del sistema.

**Estímulo:** Se debe aplicar un parche de seguridad crítico a uno de los servidores de base de datos.

**Artefacto:** El servidor de base de datos.

**Entorno:** Horario laboral normal.

**Respuesta:** Los usuarios que están usando la plataforma en ese momento no notan nada. Pueden seguir trabajando sin interrupciones porque el sistema cambia automáticamente a una copia de respaldo.

**Medida de Respuesta:**  La interrupción dura menos de un segundo y la plataforma está disponible más del 99.5% del mes.

**Escenario 3:** Atributo de Seguridad

**Fuente de Estímulo:** Un externo.

**Estímulo:** Intento de acceso no autorizado a los documentos escaneados de un usuario.

**Artefacto:** El repositorio de documentos.

**Entorno:** Tiempo de ejecución normal.

**Respuesta:** El sistema bloquea el acceso inmediatamente porque la persona no tiene permiso. Además, guarda un registro de la hora y la dirección de internet desde donde se intentó el acceso para poder investigarlo.

**Medida de Respuesta:** El intento de acceso fracasa por completo y queda registrado en el sistema de alertas.