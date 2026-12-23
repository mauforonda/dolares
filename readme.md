# Tipos de cambio en Bolivia

[Explorar datos](https://mauforonda.github.io/dolares/)

## Tipo informal del USDT a boliviano en Binance P2P

- `vwap`: Media ponderada de ofertas (_un valor justo_)
- `naive`: Valor más frecuente en el 10% extremo de ofertas (_el valor que la gente usa_)
- `median`: Mediana de ofertas

Para [compra](datos/binance/compra.csv) y [venta](datos/binance/venta.csv). 

Con datos adicionales para comprender tamaño y concentración del mercado en [compra](datos/binance/compra_mercado.csv) y [venta](datos/binance/venta_mercado.csv).

## Tipo referencial del Banco Central de Bolivia

Para [compra](datos/referencial_bcb/compra.csv) y [venta](datos/referencial_bcb/venta.csv). 

Con datos adicionales con [montos](datos/referencial_bcb/compra_monto.csv) y [tipos](datos/referencial_bcb/compra_completo.csv) diarios por banco.

## Tipo oficial

Para [compra](datos/oficial/compra.csv). El archivo histórico de [venta](datos/oficial/venta.csv) se dejó de actualizar el 26 de septiembre de 2026.

Con datos adicionales con el [detalle de compras](datos/oficial/compras_detalle.csv) y el [tipo estimado por banco](datos/oficial/bancos_detalle.csv). Sus fechas corresponden a la fecha de corte de las transacciones, no a la vigencia del TCO.

## Cotizaciones de bancos comerciales

Para [compra](datos/bancos/compra.csv) y [venta](datos/bancos/venta.csv).

## Licencia y cómo citar

- **Datos y documentación**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (véase [`LICENSE`](LICENSE)).
- **Código**: [MIT](LICENSE).

Al cierre de cada trimestre (`YYYY-Q1` a `YYYY-Q4`) se publica una versión congelada en [GitHub Releases](https://github.com/mauforonda/dolares/releases) y se archiva en Zenodo con un DOI permanente. Cada versión contiene las series históricas completas acumuladas hasta el cierre de ese trimestre.

Para citar esta base de datos en un estudio académico, utilice el **DOI de la versión específica** empleada (disponible en Zenodo) en lugar de un commit suelto. Los metadatos de citación también están en [`CITATION.cff`](CITATION.cff).

Ejemplo (APA):

> Foronda, M. (2026). *Tipos de cambio en Bolivia* (Versión 2026-Q3) [Base de datos]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX
