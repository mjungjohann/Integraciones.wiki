# Txt A
````java
***

33|805|2017-06-09|0|2|0|2|2017-07-30}
76518460-6|SERVICIOS INTEGRALES DE SEGURIDAD PRIVADA LIMITADA|GIRO|749221|||VICTORIA|SANTIAGO CENTRO|SANTIAGO||}
88888888-8||EMPRESA DE PRUEBA|GIRO|1|O¥HIGINNS|COMUNA|SANTIAGO}
|||||}
291840|0|19|55450|347290|2015-08-21T18:41:00|}
~
|SET ATALANTA M/CORTA ROJO/BLANCO M||         14.000000|UND|       7090.000000|||99260|213206RM|}
|SET ARGENTINA CELESTE/NEGRO L||         10.000000|UND|       9990.000000|||99900|214009IL|}
|SET ARGENTINA CELESTE/NEGRO XL||          4.000000|UND|       9990.000000|||39960|214009IXL|}
|SET ATALANTA M/CORTA VERDE/BLANCO M||          6.000000|UND|       7090.000000|||42540|2132066M|}
|SET ATALANTA M/CORTA VERDE/BLANCO L||          1.000000|UND|       7090.000000|||7090|2132066L|}
|SET ATALANTA M/CORTA VERDE/BLANCO XL||          1.000000|UND|       7090.000000|||7090|2132066XL|}
|MEDIA POLYESTER "LISTADO" VERDE/BLANCO||          8.000000|UND|       1420.000000|||11360|655060|}
~
D|DESCUENTO|$|15360|0|}
~
802||004112|2015-08-10||PEDIDO CLIENTE||}
802||004209|2015-08-10||PEDIDO CLIENTE||}
801||525423532|2015-08-10||ORDEN DE COMPRA||}
~
|||||||||||||}
~
\

````

El siguiente txt sera explicado campo por campo desde izquierda a derecha. Los campos están separados por el caracter | , antes y después de este caracter debe haber un dato.

## Campos

## Primera linea 
****Tipo de documento:****  En este campo debe ir el tipo de documento que se desea enviar.

****Folio del documento:**** En este campo debe ir el folio del documento.

****Emisión contable :**** Fecha de emisión del documento. Formato de la fecha:  YYYY-MM-DD(año-mes-dia).

****Tipo de despacho:**** Indica si el despacho acompaña bienes/productos y si el despacho es por cuenta del vendedor o del comprador.

****Indicador de traslado:**** Incluido en las guías de despacho para especificar el traslado de productos.

****Forma de pago:**** Indica en que forma se pagara.

****Condición de pago:**** Condiciones del pago. Largo máximo String 100 caracteres.

****Fecha de vencimiento:**** Fecha de vencimiento del documento.  Formato de la fecha:  YYYY-MM-DD(año-mes-dia).

## Segunda Linea

****Rut emisor:**** En este campo va el Rut del emisor. Debe ir sin puntos y con guión.

****Razón Social:**** Nombre por el cual se le conoce publicamente a la empresa.

****Giro del negocio**** Clasificación en a cual se clasifica su empresa de acuerdo a la actividad.

****Código de actividad económica del emisor**** Código de actividad economica dado por el SII.

****Sucursal:**** Sucursal donde se esta emitiendo el documento.

****Código sucursal:**** En este campo va el código de la sucursal inscrita en el SII

****Dirección origen de la sucursal:**** Direccion donde se esta emitiendo el documento.

****Comuna origen:**** Análogo de dirección origen de la comuna.

****Ciudad Origen:**** Análogo de dirección origen de la comuna.

****Código del vendedor:**** En este campo va el nombre del usuario.


