## Diagrama del Modelo Lógico

![Logical](https://user-images.githubusercontent.com/93722444/234407203-cdc529cd-110a-4d84-bacd-5e3a8e1f242a.png)

## Diagrama del Modelo Relacional

![Relational](https://user-images.githubusercontent.com/93722444/234407396-74d32f7e-c25d-4325-82e8-a6d62ce1d265.png)

### Archivo DataModeler
[Datamodeler_T1.zip](https://github.com/Bloque-SID/problema-de-modelado-t1/files/11326985/Datamodeler_T1.zip)

## Diagrama de Chen
![Diagrama de Chen](https://github.com/Bloque-SID/problema-de-modelado-t1/blob/main/Diagrama%20de%20Chen/Diagrama%20de%20Chen.png)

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

###Paso 2

####ProductUnit

|id |status |location|product_id|
|:----|:----|:----|:----|
|1|sold|n/a|1001|
|1|available|Warehouse 3 hall 2|1002|
|2|sold|n/a|1002|
|2|sold|n/a|1002|
|2|sold|n/a|1002|

####Review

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



