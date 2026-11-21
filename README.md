# RCSoftware Agenda

Panel web para pequeños negocios que combina **agenda de turnos**, **catálogo de productos con stock y pedidos** y **atención de clientes por WhatsApp** (con asistente de IA y traspaso a una persona cuando hace falta).

> Proyecto real, en uso y versionado (v1.0.11). Este repositorio es una **presentación del proyecto**; el código fuente y los binarios no se publican.

## Qué resuelve

Un negocio chico (peluquería, consultorio, comercio, taller) suele atender turnos y pedidos por WhatsApp de forma manual. Esta herramienta ordena eso en un solo panel, sin que el dueño tenga que ser técnico.

## Funcionalidades

**Agenda y turnos**
- Crear, actualizar y cancelar turnos desde el panel, con aviso al cliente.
- Servicios configurables y eliminación de los que no se usan.
- Calendario de atención con horarios, cierres y feriados.

**Productos, stock y pedidos**
- Catálogo con variantes, búsqueda de stock e importación de catálogo.
- Pedidos, presupuestos, encargos y retiros.
- Ventas de mostrador.

**Atención por WhatsApp**
- Integración con la API de WhatsApp Cloud (Meta) mediante webhook con verificación de firma.
- Asistente de IA (Gemini) con límites de uso por día, por minuto y por conversación.
- Atención humana asistida: alertas cuando una conversación necesita a una persona.
- Modo de prueba (*dry run*) y simulador para probar sin enviar mensajes reales.

**Cuenta, privacidad y administración**
- Cuentas por negocio con recuperación de contraseña mediante enlace de un solo uso.
- Exportación y eliminación de los datos de la cuenta.
- Portal legal con versionado de términos, privacidad, cookies, reembolsos y uso de IA, con registro de aceptación.
- Panel de administración: estado del sistema, uso de IA y copias de seguridad automáticas con retención configurable.
- Modo noche y guías de ayuda integradas para el dueño.

## Capturas

Todas las capturas usan un negocio de ejemplo con datos ficticios.

**Resumen de actividad**
![Resumen](screenshots/01-resumen.png)

**Productos y stock**, con variantes y presentaciones
![Productos y stock](screenshots/02-productos-y-stock.png)

**Ventas de mostrador**
![Mostrador](screenshots/03-mostrador.png)

**Presupuestos**
![Presupuestos](screenshots/04-presupuestos.png)

**Pedidos y retiros**
![Pedidos y retiros](screenshots/05-pedidos-y-retiros.png)

**Conversaciones de WhatsApp** con traspaso a atención humana
![Conversaciones](screenshots/06-conversaciones-whatsapp.png)

**Horarios de atención**
![Horarios](screenshots/07-horarios.png)

**Configuración del negocio**
![Configuración](screenshots/08-configuracion.png)

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | C# · ASP.NET Core 10 (Minimal APIs) |
| Base de datos | SQLite (`Microsoft.Data.Sqlite`) |
| Frontend | HTML, CSS y JavaScript sin framework (módulos ES) |
| Integraciones | WhatsApp Cloud API (Meta) · Google Gemini |
| Entrega | Compilación para Windows x64, hosting ASP.NET (SmarterASP.NET), assets precomprimidos con Brotli y gzip |

## Seguridad y privacidad

- Contraseñas almacenadas como hash; los enlaces de recuperación se guardan hasheados, expiran y se invalidan al usarse.
- Tokens de acceso de WhatsApp cifrados en la base de datos.
- Validación de firma de los webhooks de Meta.
- Límites de solicitudes y de uso de IA por negocio y conversación.
- El asistente de ayuda detecta y descarta consultas que contienen claves o contraseñas, y resiste intentos de *prompt injection*.
- Ninguna credencial vive en el código: se configuran en el servidor.

## Estado

En producción, con entregas versionadas (`1.0.x`) y control de integridad por hash SHA-256 en cada actualización.

## Contacto

¿Querés algo parecido para tu negocio? Escribime por mensaje privado en **Workana**.
