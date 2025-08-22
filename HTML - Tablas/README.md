<div style="text-align: justify">

# HTML - Tablas.

<div style="text-align: center">

<b>

¿Qué es una tabla y para qué se utiliza en `HTML`?

</b>

</div>

Las tablas son una herramienta muy eficaz para presentar datos organizados, así como para establecer el diseño de texto y gráficos en una página `HTML`. Una tabla se compone de una o varias filas, y a su vez, está formada por una o más celdas.

**Uso de las etiquetas**:

```HTML
<table>, <thead>,<th>,<tbody>,<tr>,<td> y <tfoot>
```

En este módulo utilizaremos la siguiente tabla como ejemplo.

<div style="text-align: center">

![img](Imagenes/imagen1.png)

</div>

Para comenzar a crear esta tabla, primero debemos incluir la etiqueta raíz, denominada `table`. Dentro de la etiqueta `table`, agregaremos tres etiquetas: `thead`, `tbody` y `tfoot`.

```HTML
    <table>
        <thead>

        </thead>
        <tbody>

        </tbody>
        <tfoot>

        </tfoot>
    </table>
```

Comenzaremos trabajando con la etiqueta `thead`. Dentro de esta etiqueta, agregaremos 13 etiquetas `th`. La primera `th` quedará vacía, y en las siguientes escribiremos los nombres de los meses del año.

```HTML
    <table>
        <thead>
            <th> </th>
            <th>Enero</th>
            <th>Febrero</th>
            <th>Marzo</th>
            <th>Abril</th>
            <th>Mayo</th>
            <th>Junio</th>
            <th>Agosto</th>
            <th>Septiembre</th>
            <th>Octubre</th>
            <th>Noviembre</th>
            <th>Diciembre</th>
        </thead>
        <tbody>

        </tbody>
        <tfoot>

        </tfoot>
    </table>
```
*Documento `HTML` Visualizado*:

<div style="text-align: center">

![img](Imagenes/imagen2.png)

</div>

Como podemos observar, los elementos `th` se mestran con un estilo de letra en **negrita**. Continuemos con el resto de la tabla. Ahora trabajaremos en las filas del cuerpo de la tabla, `tbody`. Las filas se crearán usando la etiqueta `tr`. En total, necesitamos 5 filas en el cuerpo de la tabla, es decir, 5 etiquetas `tr`.

```HTML
</thead>
        <tbody>
            <tr>
            
            </tr>
            <tr>
            
            </tr>
            <tr>
            
            </tr>
            <tr>
            
            </tr>
            <tr>
            
            </tr>
        </tbody>
        <tfoot>

        </tfoot>
    </table>
```
Ahora, dentro de cada `tr`, agregaremos 13 etiquedas `td`.

```HTML
    <tbody>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
```

En el primer `td` de la primera fila `tr`, escribiremos **Gastos 1**. En el siguiente, pondremos el siguiente gasto, y así sucesivamente. Puedes utilizar la imagen asignada al principio para recordar los gatos de cada celda.

```HTML
    <tbody>
        <tr>
            <td>Gastos 1</td>
            <td>$1500</td>
            <td>$2000</td>
            <td>$500</td>
            <td>$600</td>
            <td>$700</td>
            <td>$3000</td>
            <td>$500</td>
            <td>$600</td>
            <td>$5000</td>
            <td>$50</td>
            <td>$650</td>
            <td>$700</td>
        </tr>
```
Ahora, en la primera celda de cada fila, es decir, en cada primer `td` de cada `tr` escribiremos **Gastos 2**, **Gastos 3**, **Gastos 4** y **Gastos 5**.
Veamos nuestro documento a ver si podemos visualizar algún cambio.

<div style="text-align: center">

![img](Imagenes/imagen3.png)

</div>

A continuación, tendremos una introducción a `CSS`, para poder hacer las líneas de nuestra tabla.

</div>
