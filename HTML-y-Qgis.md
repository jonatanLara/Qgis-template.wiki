### Leer Campos en Qguis desde HTML
Para crear una comunicación entre html y qgis es necesario recibir la información dentro de `**[% %]**`
dentro de los símbolos de porcentaje vamos a introducir comillas dobles `""` y dentro el nombre del campo que 
queremos obtener `[%"titulo"%]`. Está la podemos mandar a llamar en un elemento html que necesitemos ejemplo 
`<p> Título: [%"titulo"%] </p>` _**Es necesario que el nombre que va dentro de valor a llamar sea el mismo de la columna de qgis**_
***

***
### Hoja de estilos
Para poderle estilos a los templates que generaremos en `html` y `qgis`, Es recomendable que nuestro estilo se escriba en la misma hoja
debajo de los meta datos  dentro de una etiqueta `<style>`. Debemos tomar en cuenta que al diseñar nuestra plantilla debemos considerar el formato y el tamaño de la hoja donde queremos imprimir nuestros reportes. `Qgis` soporta `flexbox`, pero de preferencia debemos tomar en cuenta las medidas en `pixels` ya que no queremos que se desborde el diseño. 

***
     `[% aggregate(layer:='listado_fotos',aggregate:='concatenate', expression:= '<div>'||`
     `'<p><img src="file:///'||  @project_folder || '/' || "img" || '" width="90%" height="100%"></p> '||`
     `'<p>'|| "codfoto"||' '|| "titulo"||' '|| '</p> '||`
     `'</div>', `
     `filter:= "codruta" =attributes( @atlas_feature )['cod'])`
     `%]`