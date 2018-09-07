# Archivo de texto F
````java
1~33
2~2
3~2018-05-15
6~2
7~2018-06-14
9~76518460-6
10~LOGISTICA GOURMET SPA.
11~TRANSPORTE CONSIGNACIONES
12~602300
13~HERNANDO DE AGUIRRE # 201 ; OF 1301
14~PROVIDENCIA
15~SANTIAGO
16~
17~
18~
19~88888888-8
20~ECO RIO CLARO SPA
21~EXPLOTACIONES MIXTAS
22~VIRGINIA SUBERCASEAUX 2450, PIRQUE
23~PIRQUE
24~CORDILLERA
25~apm@ingemax.com
26~
27~
28~
29~
30~
31~
32~
33~
34~
35~503892
36~0
37~19
38~95739
39~599631
40~
41~
42~
43~1~~FROSCH LAVALOZA LIQUIDO 750ML~~24~~1923~~~46152~~~~EAN13~9001531163333
43~2~~FROSCH LAVALOZA BALSAMO LIMON 500ML~~24~~1714~~~41136~~~~EAN13~4001499131189
43~3~~FROSCH LAVALOZA BALSAMO GRANADA 500ML~~24~~1714~~~41136~~~~EAN13~4001499115233
43~4~~FROSCH CREMA LIMPIEZA LAVANDA 500ML~~24~~1558~~~37392~~~~EAN13~4001499183102
43~5~~FROSCH ANTIGRASA POMELO 500ML~~24~~1923~~~46152~~~~EAN13~4001499112942
43~6~~FROSCH DETERGENTE BEBE 1,5L~~24~~5205~~~124920~~~~EAN13~4009175913609
43~7~~FROSCH DETERGENTE ALOE CONC. 1,5L~~20~~5205~~~104100~~~~EAN13~4001499159510
43~8~~FROSCH LIMPIA Y LUSTRA MUEBLES - 750ML~- POR CUENTA DEL CONSIGNANTE: ASESORIA Y COMERCIALIZADORA DP LTDA. ~24~~2621~~~62904~~~~EAN13~4001499921629
47~apm@ingemax.com
48~58264

````

****Línea 1:**** Tipo de documento.

****Línea 2:**** Numero de folio.

****Línea 3:**** Fecha de emisión.

****Línea 4:**** Forma de pago.

****Línea 5:****  Fecha de Vencimiento.

****Línea 6:**** Rut Emisor.

****Línea 7:**** Razón Social.

****Línea 8:**** Giro Emisor.

****Línea 9:**** Acteto.

****Línea 10:**** Dirección Origen.

****Línea 11:**** Comuna Origen.

****Línea 12:****  Ciudad Origen.

****Desde la línea 13 a la 15:**** Sin Dato.

****Línea 16:**** Rut receptor.

****Línea 17:**** Razón social receptor.

****Línea 18:**** Giro Receptor.

****Línea 19:**** Dirección Receptor.

****Línea 20:**** Comuna Receptor.

****Línea 21:**** Ciudad Receptor.

****Línea 22:**** Correo Receptor.

****Línea 23:**** Código interno receptor.

****Desde la línea 24 a la 31:**** (Sin datos).

****Línea 32:**** Monto neto.

****Línea 33:**** Monto no afecto o Exento.

****Línea 34:**** Tasa IVA.

****Línea 35:**** IVA.

****Línea 36:**** Monto Total.

****Desde la línea 37 a la 39:**** Sin dato.

## Desde la linea 40 el documento cambia
###Linea Numero 43
El 43 esta reservado para detalles,cada detalle debe estar separado por el carácter ~ donde el orden de los datos seria el siguiente:

****1**** Numero Línea detalle (desde 1, va en aumento).

****2**** Descripción del ítem.

****3**** Cantidad del ítem.

****4**** Precio del ítem.

****5**** Descuento del producto.

****6**** Descuento del monto.

****7**** Monto ítem.

****8**** Tipo código.

****9**** Valor Código.

****10**** código Impuesto adicional.

##Linea Numero 47
Con el numero 47 podrá agrega un correo de receptor. Al igual que en detalle después del carácter ~se ingresa el correo receptor

## Linea Numero 48
En la linea 48 se agregan observaciones. Al igual que detalle después del carácter ~ se ingresa la observación

