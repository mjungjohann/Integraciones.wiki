### Archivo de texto G

````java
->Encabezado<-
33;11002;2017-07-07;0;0;15193311-4;LESLIE MARTINEZ OVIEDO;PROVISIONES;LOS ANDES 03 POB. PUERTA DEL SOL CERRO ROBLE;LOTA;CONCEPCION;;;;SUP;;;0;
->Totales<-
0;0;0;0;6760;0;19;1284;8586;0;542;
->Detalle<-
1;GR001;RAP COLA 2 Lt x 6;3,000;1805,333;,0;0,000;;;0;5416,000;INT1;PK;;
2;SERFLETE;SERVICIO DE FLETE;1344,000;1,000000;,0;0,000;;;0;1344,000;INT1;;;
->ImpuestoRetencion<-
1;27;;542;
->Referencia<-
1;33;9999918627;2017-07-07;1;;
->Observacion<-
SUP;
SUPERVISOR;
;
->Adicionales<-
1;;
2;;
3;00-00-0;
4;;
5;SUP;
6;;
7;;
8;;
````
El siguiente txt sera explicado campo por campo desde izquierda a derecha. Los campos están separados por el caracter ;(punto y coma).

##  Encabezado

****Tipo de documento Electrónico:**** Es el Nº del tipo de documento codificado por el SII.

****Folio:**** Numero del folio del documento.

****Fecha de emisión:**** fecha de emisión del documento. Formato del la fecha: "AAAA-MM-DD"(año-mes-dia).

****Tipo de Despacho:**** ****Este campo solo es valido para guia de despacho(si no lo es, se debe dejar con valor 0)**** .Este campo indica si el documento acompaña bienes y de parte del vendedor o del comprador.

****Indicador de traslado:**** Este campo solo es valido para guías de despacho(si no lo es, se debe dejar con valor 0).

****Rut del cliente:**** Este campo es correspondiente al rut del cliente.

****Razón social del cliente:**** Este campo debe ir la razón social del cliente.

****Giro del cliente:**** Este campo se llena con el giro de la empresa.

****Dirección del cliente:**** Este campo se llena con la dirección legal del cliente(registrada en el SII).

****Comuna del cliente:****  Este campo se llena con la comuna legal del cliente(Registrada en el SII).

****Ciudad del cliente:****  Este campo se llena con la ciudad legal del cliente(Registrada en el SII).

****Email del cliente:****  Este campo corresponde a la dirección de correo electrónico del cliente, a la cual sera enviado el documento electrónico después de que se genere.

## Totales 

****Porcentaje de descuento total:**** Indica el porcentaje de recargo(si corresponde), este campo es un recargo global el cual afectara a todo el documento.

****Valor de descuento total:**** Indica el valor de recargo (si corresponde).

****Porcentaje recargo total:****  Indica el porcentaje de recargo(Solo si corresponde).

****Valor recargo total:****  Indica el valor de recargo(Solo si corresponde).

****Tasa de IVA:**** Este campo se llena con la tasa de impuesto agregado (IVA).

****IVA:****  En este campo va el valor del iva del documento, su valor deber ser entro 0 y 999.999.999.999.999.

****Total:****  Es el valor total o bruto del documento, su valor debe sen entre 0 y 999.999.999.999.999 .

****Retención:**** Es el total de la suma de de las lineas de detalle.Los impuestos están establecidos por el estado de acuerdo al producto que se va a facturar.

****Impuestos específicos:**** Es el total de la suma de los impuestos asociados a las lineas de detalle.

## Detalle

****Numero de Linea:**** Es el numero de la linea, se detalla de 1 a 60(maxímo de productos).

****Código:**** En este campo debe llenarse el Código del producto el cual maneja la empresa.

****Descripción****  Este campo debe ser llenado con la descripción del producto antes mencionado.

****Cantidad:****  En este campo se debe ingresar la cantidad del producto.

****Precio:****  Este campo debe ser llenado con el precio unitario del producto/Item (expresado en pesos).

****Porcentaje descuento:**** El porcentaje de descuento es la cantidad de descuento que se hará al producto actual.

****Valor de Descuento:**** Es el valor de descuento de cada producto/Item.

****Porcentaje Recargo:**** Este campo debe ser llenado con el porcentaje de recargo.

****Valor Recargo:**** Este campo debe ser llenado con el valor de recargo.

****Valor Exento:**** Este campo debe ser llenado con el valor exento.

****Valor:****  En este campo debe ingresarse el valor del item.

****Tipo de Código:****  En este campo se escribe el código que la empresa utiliza en el producto que se esta indicando en la linea de detalle.(si no posee un tipo de código definido se debe utilizar por defecto el tipo INT1).

****Unidad de medida:**** En este campo se debe ingresar la unidad de medida del producto,si no posee una unidad de medida definida se debe colar tipo UN.

****Descripción Larga:**** En este campo se puede describir o agregar observaciones en la linea de detalle con un Maximo de 1000 caracteres.

## ImpuestoRetencion

****Numero de la linea de impuesto Retención:**** en este campo se ingresa el numero de la linea de detalle a la cual se asociara el impuesto el retención.

****Código de impuesto o retención****  Este campo debe ser llenado con el código de impuesto o retención.

****Código producto cambio sujeto:**** Este campo corresponde al código producto cambio sujeto,Solo se debe llenar si se aplica para retenciones, en caso de impuestos este campo se debe dejar vació. 

****Monto:**** Este campo se debe llenar con el monto del impuesto.

## Referencia

****Numero linea de referencia:**** Este campo es el numero de referencia, de 1 a 20.

****Tipo Documento referencia:****  Este campo debe ser llenado con el numero del tipo de documento al cual se esta referenciando,Este numero esta codificado por el SII.

****Folio referencia:****  En este campo se ingresa el folio del documento al cual se esta referenciado.

****Fecha de referencia:**** Este campo debe ser llenado con la fecha del documento al cual se esta haciendo referencia.

****Código Referencia:**** Indica los distintos casos de referencia.

****Razón Referencia:****  

## Observacion

****Lineas de observación:****  En estos campos se pueden agregar 3 lineas donde se pueden colocar observaciones.

## Adicionales

****Campos adicionales:****  
La aplicación que leerá estos archivos cuenta con la posibilidad de poder leer 6 campos “adicionales” en el ->Encabezado<-, esto quiere decir que la cantidad de campos insertos en el ->Encabezado<- cambia de 12 a 18.En pocas palabras, si no queremos utilizar campos adicionales basta con que el ->Encabezado<- contenga los 12 campos requeridos; para el caso de utilizar los campos adicionales el ->Encabezado<- debe contener 18 campos, por lo que es obligatorio rellenar si no se indicará valor para ellos.
