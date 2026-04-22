# Gestión de Riesgos

Esta página documenta el análisis de riesgos del proyecto **Marketplace de Orquídeas**, correspondiente a los criterios de Calidad. Reúne la identificación, valoración y plan de mitigación de los eventos que pueden afectar el alcance, el cronograma o la calidad del producto.


## Matriz de riesgos

| ID  | RIESGO | PROBABILIDAD | IMPACTO | NIVEL DE RIESGO | PLAN MITIGACIÓN |
| --- | ------ | ------------ | ------- | --------------- | --------------- |
| R01 | Falla en la integración con la pasarela Wompi (paso de sandbox a producción). | Media | Alto | Alto | Probar con credenciales sandbox antes de producción, documentar el flujo de callback y mantener WhatsApp Business como canal de compra alternativo temporal. |
| R02 | Reservas de stock expiradas que no se liberan a tiempo y bloquean unidades disponibles. | Media | Alto | Alto | ReservaScheduler con @Scheduled cada 5 minutos, pruebas de carga en staging y monitoreo de logs. |
| R03 | Errores en la configuración de Google OAuth2 (dominios autorizados, scopes, redirect URIs). | Media | Alto | Alto | Configurar dominios y redirect URIs temprano en Google Cloud Console, separar perfiles de desarrollo y producción, pruebas en entorno staging. |
| R04 | Despliegue en Railway con variables de entorno faltantes o mal configuradas. | Alta | Medio | Alto | Checklist de variables obligatorias (DB, OAuth, Wompi, JWT), uso de Spring Profiles dev/prod, despliegue temprano e iterativo. |
| R05 | Límites de la capa gratuita de MySQL/Aiven (conexiones, almacenamiento). | Media | Medio | Medio | Monitoreo de métricas de consumo, optimización de consultas JPA y definir plan B de *upgrade* si se supera el límite. |
| R06 | Retrasos en la revisión y merge de Pull Requests entre integrantes. | Media | Medio | Medio | Acuerdo de tiempos de respuesta máximos, notificaciones por el chat del equipo y PRs pequeños y frecuentes. |
| R07 | Cambios en los requerimientos por parte del cliente (emprendimiento familiar). | Alta | Medio | Alto | Documentar requerimientos como Historias de Usuario versionadas, establecer control de cambios y comunicar impactos en el cronograma. |
| R08 | Pérdida o corrupción de datos por migraciones de la base de datos. | Baja | Alto | Medio | Respaldos periódicos en Aiven, migraciones versionadas y reversibles, validación previa en base de datos local. |
| R09 | Incompatibilidades de navegador o dispositivo con la aplicación React. | Media | Medio | Medio | Pruebas en Chrome, Firefox, Safari y dispositivos móviles, uso de CSS responsivo y revisiones con ESLint. |
| R10 | Disponibilidad limitada del equipo por carga académica del semestre. | Alta | Medio | Alto | Planificación de Sprints realistas, tiempo de buffer en el cronograma y comunicación temprana de bloqueos en las reuniones de sincronización. |

## Riesgos priorizados y plan detallado

Se desarrollan a continuación los tres riesgos con mayor nivel actual, identificando disparador y plan de contingencia.

### R01 — Integración con Wompi

- **Disparador**: errores en el callback de confirmación de pago al pasar del entorno de sandbox a producción, o credenciales no aceptadas por la pasarela.
- **Plan de contingencia**: habilitar el flujo de compra por WhatsApp Business como alternativa mientras se estabiliza la integración con Wompi; conservar un registro manual de órdenes para no perder ventas.

### R02 — Reservas de stock expiradas

- **Disparador**: acumulación de reservas vencidas que bloquean unidades disponibles y afectan el flow del cliente en el carrito.
- **Plan de contingencia**: ejecución manual del método liberarReservasExpiradas() desde un *endpoint* administrativo; alerta automática si el @Scheduled falla dos ejecuciones consecutivas.

### R03 — Configuración de Google OAuth2

- **Disparador**: login fallido tras el despliegue por dominios no autorizados, scopes insuficientes o redirect URIs desactualizados.
- **Plan de contingencia**: mantener un login básico con correo/contraseña como fallback hasta que OAuth2 esté estable y validado en producción.
