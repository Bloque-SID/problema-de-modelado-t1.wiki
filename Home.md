
## Descripción del ejemplo empleado

El ejemplo que proponemos es una base de datos para una tienda en línea que vende productos electrónicos, incluyendo teléfonos móviles, laptops y televisores. Este ejemplo es originalmente un resultado de un prompt a chatgpt, aunque se realizaron algunas modificaciones.

La entidad Product representa a una clase de producto electrónico. Esta puede estar relacionada con más de una ProductUnit, entidad que representa una unidad específica de Product. Por ejemplo, se tiene El product 'Google Pixel' y esta está relacionada con varias entidades que representan unidades físicas de ese celular disponibles para la venta y ubicadas en lugares que pueden ser diferentes.

Cada Product está asociada a una Brand, que representa su marca o fabricante. Por lo anterior, una Brand puede estar relacionada con más de un Product, mientras que un Product sólo pertenece a una Brand.

Además, un Product puede tener más de una Review (que corresponde a un sólo Product), la cual representa una reseña anónima.

La entidad Customer representa a un cliente de la tienda. Un cliente puede estar ligado a más de una Purchase (compra). Esto no ocurre en la vía opuesta. A su vez, existe una relación 1 a 1 entre una Purchase y una Bill, que es la factura generada para dicha compra.

Finalmente, una Purchase se relaciona con uno o más Products y a la relación entre ellos se le agrega el atributo amount, que describe cuántas veces se encuentra el Product incluido en el total de compra. Por lo anterior, un Product puede figurar en más de una Purchase y una Purchase puede incluir a más de un Product.

### Entidades fundamentales:

Estas entidades son fundamentales porque representan conceptos clave en el modelo de datos, sus atributos son necesarios para describir y almacenar información sobre la tienda en línea. Estas entidades son fuertes.

#### Producto

ID (número entero)
Nombre (cadena)
Precio (número decimal)
Descripción (cadena)

#### Marca

ID (número entero)
Nombre (cadena)
País de origen (cadena)

#### Cliente

ID (número entero)
Nombre (cadena)
Correo electrónico (cadena)
Contraseña (cadena)

#### Factura
ID (número entero)
Total de compra (número decimal)
Fecha de facturación (fecha)

### Entidades débiles

Estas entidades son débiles porque no tienen existencia propia y dependen de otra entidad para existir. 

#### Unidad de Producto:
ID (número entero)
Estado (Cadena)
Localización (Cadena)

#### Comentarios:

ID (número entero)
Contenido(cadena)
Calificación (número entero del 1 al 5)

### Entidad secundaria

Esta entidad es secundaria porque está relacionada con otra entidad principal, pero no tiene un significado independiente en la base de datos.

#### Pedido

ID (número entero)
Fecha de pedido (fecha)
Estado de pedido (cadena)
Cantidad (Entero)

## Prompts chatgpt

El primer prompt para generar el ejemplo a implementar. No se usó completamente la respuesta de este, sino que se realizaron ajustes para cumplir completamente las condiciones del enunciado.

> Proponga un ejemplo o caso de estudio a partir del cual se debe diseñar una base de datos. Su ejemplo debe cumplir con las siguientes características:
El ejemplo contiene al menos tres entidades fundamentales, cada entidad con al menos tres atributos. Los atributos de las entidades deben representar valores que pueden ser números, cadenas, fechas o conjuntos de valores.
El ejemplo contiene al menos una entidad débil.
El ejemplo contiene al menos una entidad secundaria.
El ejemplo contiene al menos dos relaciones binarias, una relación con grado tres o mayor, y al menos una relación con atributos.
En el conjunto de relaciones, el ejemplo contiene al menos una relación con cardinalidad 1..1,  al menos una relación con cardinalidad N..N y al menos una relación con cardinalidad 1..N
El ejemplo muestra la participación de las entidades en una relación. 

Para generar los inserts se usaron varios prompts que producían archivos csv. Luego, usando el siguiente snippet se conviertieron en las instrucciones insert de sql.

````
String table = "Product_Purchase";
        BufferedReader in = new BufferedReader(new FileReader(new File(table + ".csv")));
        String input;
        String[] fields = in.readLine().split(";");
        String parsedFields = "";
        for (int i=0; i<fields.length; i++) {
            if (i!=0) {
                parsedFields+=",";
            }
            parsedFields+=fields[i];
        }
        while ((input = in.readLine())!=null) {
            String[] l = input.split(";");
            String out = "INSERT INTO " + table + "(" + parsedFields + ") VALUES (";
            for (int i=0; i<l.length; i++) {
                if (i!=0) {
                    out+=",";
                }
                out+=l[i];
            }
            out +=");";
            System.out.println(out);
        }
````

En algunos prompts se solicitó una parte de la información y se empleó el prompt "continúa" para que chatgpt repitiera el proceso anterior. Esto fue necesario debido a que tras cierta cantidad de líneas la respuesta quedaba incompleta o se desviaba de lo requerido. La anterior también es la razón por la que optamos por solicitar el contenido de cada fila y no la instrucción insert completa. A continuación, los prompts empleados para cada entidad.

#### Brand

> Considera los campos de la entidad "Marca":  brand_id int,  name varchar(20),   origin_country varchar(20). Genera 50 ejemplos de marcas de productos tecnológicos. Escribe los ejemplos en formato csv separado por ;. Procura que los campos que corresponden a cadenas de texto se encuentren entre comillas simples. 

#### Product

Antes de los prompts, se ingresó al chat el contenido del csv de marcas.

> Considera los campos de la entidad producto : product_id int,  brand_id int,  name varchar(40),  price float, description varchar(120). Genera 20 ejemplos en formato csv separado por ;. el campo brand_id debe coincidir con alguna de las marcas del archivo de arriba, el nombre del producto debe corresponder a su marca real y estar relacionado correctamente con la brand_id. Asegúrate de poner entre comillas simples a las cadenas de texto.

> Continúa, evita repetir productos y recuerda que debes seguir generando en inglés (prompt realizado 3 veces)

#### Customer

> Considera los campos de la entidad cliente:  customer_id int,  name varchar(20),  email varchar(40), password varchar(20).  Genera 25 ejemplos en formato csv separado por ;. Recuerda poner entre comillas simples a las cadenas de texto (las contraseñas también son cadenas de texto). Utiliza contraseñas medianamente seguras

> Genera otros 25 de la misma manera. Empieza con la id 26.

#### Bill

> Considera los campos de la entidad factura: bill_id int,  total_price float, billing_date date, .  Genera 25 ejemplos en formato csv separado por ;. Recuerda poner entre comillas simples a las cadenas de texto . Asegúrate de que el campo billing_date corresponda a una fecha de este año o el pasado y tenga formato AAAA-MM-DD (A es año, M es mes, D es día),  Este campo debe mostrarse de una manera especial, Cada fecha debe estar precedida por la palabra DATE y luego un espacio

> Continúa

#### ProductEntity

> Considera los campos de la entidad product_entity:  product_unit_id int, product_id int, status varchar(10), location varchar(20).  Genera 25 ejemplos en formato csv separado por ;. Recuerda poner entre comillas simples a las cadenas de texto. el campo product_id debe estar entre 1 y 50. El campo status puede tener como valor a la cadena de texto available o sold (pon este valor con comillas simples). Si el status es 'available' el campo location debe ser 'Warehouse x hall y' en donde x, y son cualquier número entero. Si el status es 'sold' el campo location debe ser 'n/a'.

> Continúa

#### Review

Antes de los prompts, se ingresó al chat el contenido del csv de productos.


> Considera los campos de la entidad reseña: review_id int, product_id int, score int, content varchar(120).  Genera 25 ejemplos en formato csv separado por ;. Recuerda poner entre comillas simples a las cadenas de texto. El product_id debe estar entre 1 y 50. Para el campo content genera un comentario de máximo 120 caracteres que corresponda a una reseña del producto que coincida con dicha id en la información que te acabo de proporcinar.

> Continúa

#### Purchase

Antes de los prompts, se ingresó al chat el contenido del csv de facturas.

> Considera los campos de la entidad compra: purchase_id int, customer_id int, bill_id int, order_date date, status varchar(10). Genera 25 ejemplos en formato csv separado por ;. Recuerda poner entre comillas simples a las cadenas de texto. El customer_id debe estar entre 1 y 50. Para el campo bill_id toma un número del 1 al 50. Para el campo order_date pon el mismo valor que haya en el campo billing_date de la factura que tenga la bill_id que elegiste. Recuerda que cada fecha debe estar precedida por la cadena DATE y un espacio. El valor del campo status debe ser 'finished' o 'not finished' (no olvides las comillas).

> Continúa

#### Tabla pivote (Product - Purchas)

> Considera los campos de la entidad product_purchase: amount int, bill_id int, product_id int. Genera 50 ejemplos en formato csv separado por ;.Los campos bill_id y product_id deben estar entre 1 y 50. El campo amount no puede ser 0 ni negativo, idealmente no debería superar al 10.



## Diagrama del Modelo Lógico

![Logical](https://user-images.githubusercontent.com/93722444/234428482-9c3d527f-2084-49aa-9413-016a037bbede.png)

## Diagrama del Modelo Relacional

![Relational](https://user-images.githubusercontent.com/93722444/234428511-c6578775-0478-48f6-bb04-c220cf3a13ac.png)

### Archivo DataModeler

[Datamodeler_T1.zip](https://github.com/Bloque-SID/problema-de-modelado-t1/files/11327520/Datamodeler_T1.zip)

## Diagrama de Chen
![Diagrama de Chen](https://github.com/Bloque-SID/problema-de-modelado-t1/blob/main/Diagrama%20de%20Chen/Diagrama%20de%20Chen.png)

### Link

https://drive.google.com/file/d/1MOsKgSGRnylpj1SBKw6lXhvliJvMlb-Y/view?usp=sharing

## Transformación paso a paso 
### Paso 1

#### Product

|id|name|price|description|
|:----|:----|:----|:----|
|1001|ZenBook UX425EA|2500|Procesador Intel Core i7, 16GB RAM, 512GB SSD.|
|1002|UltraSharp U2719D|1200|Pantalla IPS de 27 pulgadas, resolución QHD 2560x1440, compatibilidad con HDR10.|
|1003|Galaxy Tab S7 FE|1400|Pantalla Super AMOLED de 12.4 pulgadas, 6GB RAM, 128GB almacenamiento, batería de 10,090 mAh.|
|1004|MacBook Pro M1|4000| Procesador Apple M1, 16GB RAM, 1TB SSD, pantalla Retina de 16 pulgadas, Touch Bar y Touch ID.|

#### Brand

|id|name|origin_country|
|:----|:----|:----|
|1|Asus|Taiwan|
|2|Acer|Taiwan|
|3|Dell|USA|
|4|MSI|Taiwan|
|5|HP|USA|
|6|Samsung|Corea del sur|
|7|Apple|USA|
|8|Huawei|China|

#### Costumer

|id|name|email|password|
|:----|:----|:----|:----|
|1001|Juan Perez|juanperez@gmail.com|12345a|
|1002|Ana Rodriguez|ana_rodriguez@hotmail.com|abc123|
|1003|Roberto Gomez|roberto_gomez@yahoo.com|qwerty|
|1004|Maria Garcia|maria.garcia@outlook.com|password123|

#### Purchase

|id|date|status|
|:----|:----|:----|
|1001|10/10/2022|Finished|
|1002|11/10/2022|Not Finished|
|1003|12/10/2022|Finished|

#### Bill

|id|total_purchase|date|
|:----|:----|:----|
|1001|100000|15/10/2022|
|1002|150000|12/10/2022|

### Paso 2

#### ProductUnit

|id |status |location|product_id|
|:----|:----|:----|:----|
|1|sold|n/a|1001|
|1|available|Warehouse 3 hall 2|1002|
|2|sold|n/a|1002|
|2|sold|n/a|1002|
|2|sold|n/a|1002|

#### Review

|id|score|content|product_id|
|:----|:----|:----|:----|
|1|1|Muy malo|1001|
|1|5|Excelente|1004|
|2|3|Meh|1002|

### Paso 3

#### Purchase

|id|oder_date|status|bill_id|
|:----|:----|:----|:----|
|1001|10/10/2022|Finished|1001|
|1002|11/10/2022|Not Finished|N/A|
|1003|12/10/2022|Finished|1002|

### Paso 4 

#### ProductUnit 
**avillota: Esto está repetido, ya se definió en el punto 2**
|id |status |location|product_id|
|:----|:----|:----|:----|
|1|sold|n/a|1001|
|1|available|Warehouse 3 hall 2|1002|
|2|sold|n/a|1002|
|3|sold|n/a|1002|

#### Product

|id|name|price|description|brand_id|
|:----|:----|:----|:----|:----|
|1001|ZenBook UX425EA|2500|Procesador Intel Core i7, 16GB RAM, 512GB SSD.|1|
|1002|UltraSharp U2719D|1200|Pantalla IPS de 27 pulgadas, resolución QHD 2560x1440, compatibilidad con HDR10.|3|
|1003|Galaxy Tab S7 FE|1400|Pantalla Super AMOLED de 12.4 pulgadas, 6GB RAM, 128GB almacenamiento, batería de 10,090 mAh.|6|
|1004|MacBook Pro M1|4000| Procesador Apple M1, 16GB RAM, 1TB SSD, pantalla Retina de 16 pulgadas, Touch Bar y Touch ID.|7|

#### Review
**avillota: Esto también está repetido, ya se definió en el punto 2**
|id|score|content|product_id|
|:----|:----|:----|:----|
|1|1|Muy malo|1001|
|1|5|Excelente|1004|
|2|3|Meh|1002|

#### Purchase

|id|date|status|bill_id|customer_id|
|:----|:----|:----|:----|:----|
|1001|10/10/2022|Finished|1001|1001|
|1002|11/10/2022|Not Finished|N/A|1002|
|1003|12/10/2022|Finished|1002|1005|

### Paso 5

#### Product_Purchase

|purchase_id|product_id|amount|
|:----|:----|:----|
|1001|1001|1|
|1001|1002|2|
|1003|1002|3|



