# Generador de TXT de albaranes

Herramienta web, en un único archivo HTML, con dos partes:

1. **Generador de TXT:** convierte los informes de albaranes de varios proveedores en el fichero TXT de ancho fijo (109 caracteres por línea) que pide el sistema de facturación y asigna a cada línea su centro de coste.
2. **Revisar albaranes escaneados** (añadido en noviembre de 2026): lee los albaranes en papel escaneados y los coteja con lo grabado en el CRM, para saber cuáles cuadran y cuáles hay que mirar.

Las hice para automatizar dos tareas que repetía en mi trabajo.

## El problema

Cada quincena llegaban los informes Excel de los proveedores. Con los de octubre de 2026 como referencia, eran unos **190 bloques de centro y 3.500 líneas** entre las dos empresas. El proceso a mano era este:

1. Copiar el código de cada centro (por ejemplo EMB001) en todas las líneas de su bloque, hasta llegar al siguiente centro.
2. Borrar las filas con el nombre del centro y las de «TOTAL CLIENTE» (unas 340 por quincena).
3. Quitar las columnas que sobran y pegar el resultado en una plantilla Excel.
4. Sacar de la plantilla el TXT de 109 caracteres por línea.

## Qué hace

- **Lee los informes de tres proveedores con formatos distintos:** informe por bloques de centro, listado de albaranes y sumario de facturación. Las columnas se localizan por el texto de su cabecera, no por su posición.
- **Asigna el centro de coste** a cada línea a partir de la hoja ALMACENES del libro maestro.
- **Gestiona los centros:** detecta los nuevos y permite darlos de alta, y además buscar, modificar o quitar centros y guardar el Excel actualizado.
- **Avisa antes de generar:** centros sin albaranes, productos sin precio y filas con datos incompletos. Si se decide seguir, crea un TXT parcial sin esas filas, siempre después de pedir confirmación.
- **Valida el resultado:** cada campo debe tener su ancho exacto y cada línea, 109 caracteres. Nunca se inventan precios ni cantidades.
- **Todo ocurre en el navegador:** ningún archivo sale del equipo.

### Formato de cada línea (109 caracteres)

| Campo | Ancho | Campo | Ancho |
|---|---|---|---|
| Código de proveedor | 6 | Cantidad × 100 | 10 |
| Código de centro o cliente | 10 | Signo de la cantidad | 1 |
| Albarán o pedido | 10 | Descuento | 4 |
| Fecha (AAAAMMDD) | 8 | Empresa | 3 |
| Artículo | 15 | Centro de coste | 6 |
| Unidad | 3 | Relleno con ceros | 15 |
| Precio × 1000 | 11 | Código de proveedor | 6 |
| Signo del precio | 1 | | |

## Resultado

| | Por quincena |
|---|---|
| A mano | 45-70 minutos |
| Con la herramienta | unos 5 minutos |

El ahorro es de **1,5 a 2 horas al mes, unas 18-26 horas al año (unas 3 jornadas de trabajo)**. A eso se suma que desaparecen los errores de copiar y borrar filas a mano en ficheros de miles de líneas.

## Cómo se usa el generador

1. Abrir `index.html` en el navegador (Edge o Chrome). No hace falta instalar nada.
2. Elegir el proveedor y la empresa.
3. Arrastrar los informes del proveedor y el libro Excel con la hoja ALMACENES.
4. Escribir la fecha de exportación y pulsar **Generar TXT de 109 caracteres**.
5. Si hay avisos, revisarlos; después, descargar el TXT.

---

# Añadido: revisar albaranes escaneados

Es la pestaña **Revisar albaranes escaneados** de la misma página.

## El problema

Los albaranes de los proveedores llegan en papel. Antes de facturar hay que comprobar, uno a uno, que lo grabado en el CRM coincide con el papel: el precio de cada referencia o, si el albarán no trae precios, que las referencias sean las mismas. Con un montón de albaranes de proveedores distintos, cada uno con su formato, es lento y es fácil pasar algo por alto.

## Qué hace

- **Lee el PDF del escáner entero, sin ordenar.** Si el PDF ya trae texto lo usa directamente; si no, reconoce el texto de la imagen (OCR) dentro del propio navegador.
- **Encuentra el número de albarán en cada hoja** y lo busca en el Excel del CRM. Un albarán de varias hojas se junta solo.
- **Primero comprueba el total:** si el total del CRM, sin IVA o con IVA, aparece en la hoja, el albarán cuadra. Si no, compara línea a línea: precios por referencia o, si no hay precios, las referencias (o productos con una descripción muy parecida).
- **Admite dos Excel del CRM a la vez:** el de líneas (Nº Albarán Prov., CodRefProv, Cantidad, Precio…) y el resumen de albaranes pendientes de facturar (Nº Externo, Importe sin IVA, Importe Total). Los que solo están en el resumen se comprueban por el total.
- **Separa el resultado en pestañas:** No cuadran, Para revisar, Sin identificar y Cuadran. Al pinchar en un albarán se ve a la izquierda lo grabado en el CRM y lo que no cuadra o falta, y a la derecha la imagen escaneada, con el total sin y con IVA debajo. Con las flechas del teclado se pasa al anterior o al siguiente.
- **Propone candidatos para los no identificados** («Es este») y tiene un botón para copiar el número de albarán y buscarlo en el CRM.
- **Aprende de cada proveedor:** la forma de su número de albarán (por ejemplo «ALB» + 7 cifras), la palabra que lo acompaña y si trae precios. Lo aprende de los albaranes que cuadran y de los que se confirman a mano, y lo usa para identificar hojas difíciles de leer. Se guarda en el navegador y se puede consultar, olvidar o copiar en un .json desde el panel «Lo aprendido».
- **Descarga el resultado en Excel**, con el estado y los totales de cada albarán.
- **Todo ocurre en el navegador y sin Internet:** las librerías y los datos del OCR van dentro de la página. Ningún archivo sale del equipo.

## Resultado

En una prueba con un PDF de 45 hojas y los dos Excel del CRM, 37 albaranes cuadraron sin intervención y 5 quedaron sin identificar (uno de ellos no estaba grabado en el CRM). Solo hubo que mirar a mano los que no cuadraban o no se identificaban.

## Cómo se usa el revisor

1. Abrir `index.html` en el navegador y pulsar la pestaña **Revisar albaranes escaneados**.
2. Arrastrar el PDF (o los PDF o imágenes) del escáner.
3. Arrastrar el Excel o los Excel del CRM. Conviene sacarlos con un rango de fechas amplio.
4. Pulsar **Comparar** y esperar a que lea todas las hojas.
5. Revisar por este orden: **No cuadran → Para revisar → Sin identificar → Cuadran**.
6. Si se quiere, descargar el resultado en Excel.

---

## Tecnología

HTML, CSS y JavaScript, sin servidor ni instalación. Lleva integradas estas librerías, todas con licencia Apache 2.0:

- [SheetJS](https://sheetjs.com/): leer y escribir Excel.
- [pdf.js](https://mozilla.github.io/pdf.js/): abrir los PDF del escáner.
- [Tesseract.js](https://tesseract.projectnaptha.com/) con los datos de idioma español: reconocer el texto de las imágenes.

Por llevar el OCR dentro, la página pesa unos 11 MB.

## Nota

Esta es una versión pública anonimizada: los nombres de las empresas y de los proveedores, y los códigos internos, se han sustituido por otros genéricos (Proveedor A/B/C, Empresa A/B, 000001…), y en el revisor los ejemplos de números de albarán y de proveedor. La lógica es la misma que la de la versión que uso en el trabajo.
