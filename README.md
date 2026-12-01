# Split the Bill

Aplicación web para calcular el aporte que debe hacer cada persona cuando se organiza un evento grupal: paseos, viajes, reuniones y similares. Funciona 100 % en el navegador, sin backend ni registro.

**Abrir la app:** https://maucoro08.github.io/app-split-the-bill/

## Descripción

Con el costo del evento, sus gastos y las personas que participan, la app calcula:

- La cuota que le corresponde a cada integrante, según días, noches y porcentaje de pago.
- Cuánto falta por cubrir cuando no se llena el cupo del evento.
- El estado del recaudo: quién pagó, cuánto y qué saldo queda pendiente, por persona y por familia.
- Un resumen para imprimir o guardar en PDF y un mensaje listo para copiar a WhatsApp.

## Prerrequisitos

Solo un navegador moderno. Los datos se guardan en el `localStorage` del navegador y no se envían a ningún servidor.

## Instalación

No requiere instalación. Este repositorio contiene únicamente el build (`index.html`, un solo archivo). Para usarlo sin conexión, basta con descargar ese archivo y abrirlo en el navegador.

## Cómo utilizar

1. Abrir la app y crear un paseo (o cargar el ejemplo de la pantalla de bienvenida).
2. En **Configuración**, definir días, noches, cupo máximo y redondeo.
3. En **Gastos**, registrar los gastos del evento y su modo de cobro (fijo por día, fijo total, por persona por día o por persona).
4. En **Integrantes**, agregar a las personas con su familia, tipo, días y porcentaje de pago.
5. Pulsar **Calcular** y revisar **Cuadre & Fantasma** para ver el faltante y repartirlo.
6. Usar **Pagos** para llevar el recaudo y **Resumen / Compartir** para enviar las cuotas.

Se puede exportar e importar todos los datos en JSON desde el menú de la cabecera, para respaldarlos o pasarlos a otro dispositivo.

## Wiki

Sin wiki publicada. El código fuente y la documentación están en el repositorio de desarrollo: https://github.com/Maucoro08/project-archive/tree/main/experiments/group-split

## Contribuyentes

- Mauricio Coronado ([@Maucoro08](https://github.com/Maucoro08))

## Soporte

Reportar errores o sugerencias en los [Issues](https://github.com/Maucoro08/project-archive/issues) del repositorio de desarrollo, o por correo a mauricio.coronado08@gmail.com.

## Versión

`0.0.0`

## Autores

- Mauricio Coronado — mauricio.coronado08@gmail.com

## Licencia

Pendiente de definir. Mientras tanto, todos los derechos están reservados por los autores.

## Estado del proyecto

En desarrollo. Experimento sin release estable.

> Este repositorio es generado automáticamente por `npm run deploy`. No editar a mano: los cambios se pierden en el siguiente despliegue.
