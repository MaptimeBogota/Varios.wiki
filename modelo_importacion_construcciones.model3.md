Este archivo es usado por QGIS para preparar los datos y poderlos importar en JOSM.

# Videos

Este modelo es el resultado de estas sesiones de MaptimeBogota, las cuales están publicadas en YouTube:

* [https://www.youtube.com/watch?v=gJSq_JpS-hE](https://www.youtube.com/watch?v=gJSq_JpS-hE)
* [https://www.youtube.com/watch?v=xaSHECR0EKQ](https://www.youtube.com/watch?v=xaSHECR0EKQ)

# Reconocimientos

* La metodología fue explicada por Leonardo Gutiérrez (@leoguti).
* El modelo fue creado por Juan Melo.

# Proceso

Los datos se descargan de la página: https://geoportal.igac.gov.co/contenido/datos-abiertos-catastro

Ahí se descarga un archivo Shape: SHP R_CONSTRUCCION

Dicho archivo se abre en QGIS (como se muestra en el video). El archivo tiene las siguientes columnas / propiedades / campos por geometría:

    | codigo | terreno_co | tipo_const | tipo_domin | numero_pis | numero_sot | numero_mez | numero_sem | cod_ant |

Para una geometría dado los valores son los siguientes

```
codigo: 084360003000000010096000000000
terreno_co: 084360003000000010096000000000
tipo_const: CONVENCIONAL
tipo_domin: PRIVADO
numero_pis: 1
numero_sot: 0
numero_mez: 0
numero_sem: 0
cod_ant: 08436000300010096000
```

A partir de estos datos, tomamos el `codigo` y el `numero_pis` que los convertimos en `ref:codcat` (código catastro) y `building:levels`.

Esta conversión se hace gracias al archivo "modelo_importacion_construcciones.model3".