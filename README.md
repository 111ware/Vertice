# Vertice

Gestión comercial para **ferreterías y corralones** de Argentina: stock y precios, mostrador, presupuestos, entregas, cuentas corrientes y caja diaria, en un solo programa pensado para el día a día del local.

> Proyecto real y en desarrollo activo (versión 1.1). Este repositorio es una **presentación del proyecto**: el código fuente no se publica.

![Dashboard](screenshots/01-resumen.png)

## Qué resuelve

En una ferretería o un corralón, el stock, los presupuestos, las señas y las cuentas de los clientes suelen repartirse entre cuadernos, planillas y mensajes. Vertice ordena todo eso en un panel simple, que el dueño y los empleados pueden usar sin ser técnicos.

## Funciones

**Stock y precios**
- Productos con SKU, alias, código de barras y presentaciones (bolsa, metro, kg, unidad, etc.).
- Stock físico, reservado y disponible, con aviso de productos bajo mínimo.
- Reposición, compras e historial de movimientos.
- Importación desde Excel o CSV, exportación y actualización masiva de precios con vista previa.
- Compatible con lectores de código de barras USB.

**Mostrador**
- Ventas rápidas con búsqueda por nombre, código o lector.
- **Precios según la forma de pago**: descuento en efectivo o recargo con tarjeta de crédito, configurables por el comercio.
- Ventas en espera y anulación con motivo.

**Presupuestos**
- Presupuestos con vigencia, estados (borrador, emitido, aceptado, rechazado) y PDF listo para imprimir o compartir por WhatsApp.
- El PDF muestra el total según cada forma de pago.

**Entregas y pedidos**
- Pedidos desde un presupuesto o directos, con preparación, espera de materiales y retiro.
- Agenda de entregas y entregas parciales.
- **Nota de entrega** en PDF, sin precios y con renglones de firma, para que el cliente firme lo que recibe.

**Cuentas corrientes y caja**
- Saldo por cliente, cobros, señas y devoluciones, con estado de cuenta exportable.
- Resumen de caja del día por medio de pago y turnos de caja.

**General**
- Modo claro y oscuro, guía de uso integrada y glosario.
- Verificación en dos pasos opcional para la cuenta administradora.
- Respaldos automáticos.

Los presupuestos y las notas de entrega llevan la leyenda **"Documento no válido como factura"**: Vertice no emite facturas electrónicas.

## Vertice Desktop

La edición de escritorio para Windows funciona **sin internet** y guarda los datos en el propio local.

- **Una PC o varias:** una computadora es la **PC principal** (guarda los datos) y las demás son **terminales** que trabajan sobre los mismos datos por la red del local. La conexión entre ellas va cifrada y sólo acepta equipos de la red interna.
- **Instalación simple:** un instalador para Windows 10 u 11 que incluye todo lo necesario.
- **Respaldos** diarios en un pendrive o disco externo.
- **Licencia de uso:** prueba de 7 días, abono mensual o pago único. Todas las versiones nuevas están incluidas, sin costo adicional. Si la licencia vence, los datos nunca se bloquean: se pueden consultar, exportar y respaldar.
- **Actualizaciones** verificadas antes de instalarse.

## Capturas

Todas las capturas usan un negocio de ejemplo con datos ficticios.

**Stock y precios**, con disponible, reservado y avisos de stock bajo
![Stock y precios](screenshots/02-stock-y-precios.png)

**Mostrador**, con descuento por pago en efectivo
![Mostrador](screenshots/03-mostrador.png)

**Presupuestos** y sus estados
![Presupuestos](screenshots/04-presupuestos.png)

**Entregas y pedidos**
![Entregas y pedidos](screenshots/05-entregas-y-pedidos.png)

**Cuentas corrientes**
![Cuentas corrientes](screenshots/06-cuentas-corrientes.png)

**Configuración** del negocio y precios según la forma de pago
![Configuración](screenshots/07-configuracion.png)

**Modo oscuro**
![Modo oscuro](screenshots/08-modo-oscuro.png)

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4 y Motion |
| Backend | C# · ASP.NET Core 10 (Minimal APIs) |
| Base de datos | SQLite (`Microsoft.Data.Sqlite`) |
| Escritorio | Windows Forms con Microsoft Edge WebView2 e instalador NSIS |
| Red del local | HTTPS con certificado propio de cada local y vinculación por código |
| Licencias y actualizaciones | Códigos y manifiestos firmados digitalmente (ECDSA P-256) |

## Seguridad y datos

- Importes guardados en centavos y stock con control de versiones para evitar errores por operaciones simultáneas.
- Contraseñas guardadas como hash, sesiones con cookies seguras y límites de intentos.
- Cada negocio ve sólo sus propios datos.
- Las terminales verifican que se conectan a la PC principal correcta antes de enviar datos.
- Ninguna credencial vive en el código.

## Estado

En desarrollo activo, con entregas versionadas, pruebas automáticas de regresión en cada versión y control de integridad por hash SHA-256 en cada instalador.

## Contacto

¿Tenés una ferretería o un corralón y querés probar Vertice durante una semana? Escribime a **[ramirocamelinoe@gmail.com](mailto:ramirocamelinoe@gmail.com)**.
