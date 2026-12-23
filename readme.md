# Tipos de cambio en Bolivia

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25582906.svg)](https://doi.org/10.5281/zenodo.25582906)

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

Al cierre de cada trimestre (`YYYY-Q1` a `YYYY-Q4`) se publica una versión congelada en [GitHub Releases](https://github.com/mauforonda/dolares/releases) y se archiva en [Zenodo](https://doi.org/10.5281/zenodo.25582906) con un DOI permanente. Cada versión contiene las series históricas completas acumuladas hasta el cierre de ese trimestre.

El DOI general del proyecto (que siempre apunta a la última versión) es [`10.5281/zenodo.25582906`](https://doi.org/10.5281/zenodo.25582906). Para citar esta base de datos en un estudio académico, utilice el **DOI de la versión específica** empleada (disponible en la ficha de Zenodo) en lugar de un commit suelto. Los metadatos de citación también están en [`CITATION.cff`](CITATION.cff).

Ejemplo (APA):

> Foronda, M. (2026). *Tipos de cambio en Bolivia* [Base de datos]. Zenodo. https://doi.org/10.5281/zenodo.25582906
