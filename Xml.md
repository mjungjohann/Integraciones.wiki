# Archivo Xml

````java
<?xml version="1.0" encoding="ISO-8859-1"?>
<Documento>
	<Encabezado>
		<IdDoc>
			<TipoDTE>33</TipoDTE>
			<Folio>1</Folio>
			<FchEmis>2018-09-05</FchEmis>
			<FmaPago>2</FmaPago>
		</IdDoc>
		<Emisor>
			<RUTEmisor>76518460-6</RUTEmisor>
			<RznSoc>SERVICIOS INTEGRALES DE SEGURIDAD PRIVADA LIMITADA</RznSoc>
			<GiroEmis>SERVICIOS INTEGRALES DE SEGURIDAD</GiroEmis>
			<Acteco>749221</Acteco>
			<DirOrigen>Quitalmahue N° 2202</DirOrigen>
			<CmnaOrigen>Buin</CmnaOrigen>
			<CiudadOrigen>Maipo</CiudadOrigen>
			<CdgVendedor>cabello</CdgVendedor>
		</Emisor>
		<RUTMandante>1-9</RUTMandante>
		<Receptor>
			<RUTRecep>88888888-8</RUTRecep>
			<RznSocRecep>EMPRESA PRUEBAS 8AAASSSSS</RznSocRecep>
			<GiroRecep>VENTA AL POR MAYOR DE MUEBLES</GiroRecep>
			<Contacto>999</Contacto>
			<DirRecep>SIN DIRECCION</DirRecep>
			<CmnaRecep>NONE</CmnaRecep>
			<CiudadRecep>NONE</CiudadRecep>
		</Receptor>
		<RUTSolicita>0-0</RUTSolicita>
		<Transporte>
			<Patente>yy-8888</Patente>
			<Chofer>
				<RUTChofer>18783312-4</RUTChofer>
				<NombreChofer>peter rock</NombreChofer>
			</Chofer>
			<DirDest>Pasaje X Edificio Y</DirDest>
		</Transporte>
		<Totales>
			<MntNeto>2755</MntNeto>
			<MntExe>1805</MntExe>
			<TasaIVA>19.0</TasaIVA>
			<IVA>523</IVA>
			<ImptoReten>
				<TipoImp>27</TipoImp>
				<TasaImp>10.0</TasaImp>
				<MontoImp>171</MontoImp>
			</ImptoReten>
			<MntTotal>5264</MntTotal>
		</Totales>
	</Encabezado>
	<Detalle>
		<NroLinDet>1</NroLinDet>
		<CdgItem>
			<TpoCodigo>EAN</TpoCodigo>
			<VlrCodigo>1234</VlrCodigo>
		</CdgItem>
		<NmbItem>TEst</NmbItem>
		<QtyItem>1</QtyItem>
		<UnmdItem>UNID</UnmdItem>
		<PrcItem>1000</PrcItem>
		<DescuentoPct>10.0</DescuentoPct>
		<DescuentoMonto>100</DescuentoMonto>
		<CodImpAdic>27</CodImpAdic>
		<MontoItem>900</MontoItem>
	</Detalle>
	<Detalle>
		<NroLinDet>2</NroLinDet>
		<CdgItem>
			<TpoCodigo>EAN</TpoCodigo>
			<VlrCodigo>1234</VlrCodigo>
		</CdgItem>
		<NmbItem>test 2</NmbItem>
		<QtyItem>1</QtyItem>
		<PrcItem>1000</PrcItem>
		<CodImpAdic>27</CodImpAdic>
		<MontoItem>1000</MontoItem>
	</Detalle>
	<Detalle>
		<NroLinDet>3</NroLinDet>
		<CdgItem>
			<TpoCodigo>EAN</TpoCodigo>
			<VlrCodigo>1234</VlrCodigo>
		</CdgItem>
		<NmbItem>test 3</NmbItem>
		<QtyItem>1</QtyItem>
		<PrcItem>1000</PrcItem>
		<MontoItem>1000</MontoItem>
	</Detalle>
	<Detalle>
		<NroLinDet>4</NroLinDet>
		<CdgItem>
			<TpoCodigo>EAN</TpoCodigo>
			<VlrCodigo>1234</VlrCodigo>
		</CdgItem>
		<IndExe>1</IndExe>
		<NmbItem>test 4</NmbItem>
		<QtyItem>1</QtyItem>
		<PrcItem>1000</PrcItem>
		<MontoItem>1000</MontoItem>
	</Detalle>
	<Detalle>
		<NroLinDet>5</NroLinDet>
		<CdgItem>
			<TpoCodigo>EAN</TpoCodigo>
			<VlrCodigo>1234</VlrCodigo>
		</CdgItem>
		<IndExe>1</IndExe>
		<NmbItem>test 5</NmbItem>
		<QtyItem>1</QtyItem>
		<PrcItem>1000</PrcItem>
		<DescuentoPct>10.0</DescuentoPct>
		<DescuentoMonto>100</DescuentoMonto>
		<MontoItem>900</MontoItem>
	</Detalle>
	<DscRcgGlobal>
		<NroLinDR>1</NroLinDR>
		<TpoMov>D</TpoMov>
		<TpoValor>%</TpoValor>
		<ValorDR>5.0</ValorDR>
	</DscRcgGlobal>
	<DscRcgGlobal>
		<NroLinDR>2</NroLinDR>
		<TpoMov>D</TpoMov>
		<TpoValor>%</TpoValor>
		<ValorDR>5.0</ValorDR>
	</DscRcgGlobal>
	<Referencia>
		<NroLinRef>1</NroLinRef>
		<TpoDocRef>801</TpoDocRef>
		<FolioRef>999</FolioRef>
		<FchRef>2018-09-05</FchRef>
		<RazonRef>ORDEN DE COMPRA</RazonRef>
	</Referencia>
</Documento>
````

Al generar este tipo de documento usted tiene 2 opciones
1: Dejar el folio vacío y nosotros nos encargamos de indicar el numero del folio.

2:Usted envía el numero del folio.

****Si usted escoge la opción 1 debe dejar el campo folio vacío.****

## Tag Encabezado

****TipoDTE:**** Este campo indica que tipo de documento esta emitiendo.

****Folio:**** Este campo es el folio autorizado por el SII.

****FchEmis:**** Campo con la fecha de emisión  del documento.

****TipoDespacho:**** indica si el documento es acompañado por bienes y si el despacho es por cuenta del vendedor o del comprador.

****IndTraslado:**** Solo para guías de despacho,indica tipo de traslado de mercadería.

****Indicador Servicio:**** Se indica si la transacción corresponde a la prestación de un servicio.

****FmaPago:**** Indica la forma de pago,Si este campo no existe se entenderá que tiene valor 2.

****FmaPagExp:**** Campo Solo para nota crédito/ debito/ guía de despacho.

****FchVenc:****  Fecha de vencimiento, formato de fecha:  (AAAA-MM-DD).

## Fin tag Encabezado

## Tag Emisor

****RUTEmisor:**** Rut del emisor del documento con guion y sin puntos.

****GiroEmis(Para facturas)/GiroEmisor(Para boletas):**** Glosa indicando giro del emisor.

****Acteco:**** Código de actividad económica del emisor del documento.

****CdgSIISucur:**** Código numérico entregado por el SII, que identifica a cada sucursal.

****DirOrigen:**** Dirección donde se emite el documento o de la dirección donde se despacha.

****CmnaOrigen:**** Comuna de donde se emite el documento, análogo a dirección origen.

****CiudadOrigen:**** Ciudad donde se emite el documento, análogo a dirección origen.

****CdgVendedor:**** Glosa con identificador del vendedor.

****IdAdicEmisor:**** Solo para documentos utilizados en exportaciones.

****CdgVendedor:**** Glosa con identificador del vendedor.

## Fin tag Emisor

## Tag Rut demandante 

****RUTMandante:**** Corresponde al RUT del demandante si el total de la venta o servicio es por cuenta de otro el cual es responsable del IVA devengado en el período Con guión y dígito verificador.
## Fin tag Demandante

## Tag Receptor

****RutRecep:**** Rut del receptor sin puntos y con guión.

****RznSocRecep:**** Razón social del receptor.

### Tag Extranjero

****Nacionalidad:**** Nacionalidad del emisor extranjero.

### Fin tag Extranjero

****GiroRecep:****  Glosa impresa indicando giro del receptor.

****Contacto:**** Glosa con nombre y teléfono de contacto en empresa del receptor.

****DirRecep:**** Dirección Legal del Receptor (registrada en el SII). En caso de documentos de exportación, corresponde a la dirección en el extranjero del Receptor

****CmnaRecep:**** Análogo a Dirección Receptor.

****CiudadRecep:**** Análogo a Dirección receptor, Este campo es obligatoria para factura de exportación.

