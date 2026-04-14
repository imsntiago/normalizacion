# Taller de práctica Normalización de bases de datos

El objetivo de esta actividad es aplicar los principios de las tres formas normales 
(1FN, 2FN y 3FN) para estructurar adecuadamente esta tabla, optimizando la 
eficiencia de almacenamiento y asegurando la integridad de los datos.
Se compartirá un archivo de Excel con la tabla a normalizar según le corresponda.

## Tabla #2 Órdenes de Compra y Envíos

Descripción de la Tabla: La tabla proporcionada detalla órdenes de compra y 
envíos realizados por clientes a través de un sistema de ventas. Cada registro 
incluye:

• OrderID: Identificador único de la orden.
• OrderDate: Fecha de la orden.
• CustomerID: Identificador del cliente.
• CustomerName: Nombre del cliente.
• CustomerAddress: Dirección del cliente.
• ProductID: Identificador del producto.
• ProductName: Nombre del producto.
• Quantity: Cantidad del producto ordenada.
• UnitPrice: Precio unitario del producto.
• TotalPrice: Precio total de la orden.
• ShipDate: Fecha de envío.
• ShipperName: Nombre de la empresa de envío.
• ShipperContact: Contacto de la empresa de envío.

## Solución

Table sin Normalizar:

![Tabla sin Normalizar](assets/NO-FN.png)

* 1 Forma Normal:

![1FN](assets/FN-1.png)

![1FN](assets/FN-1(2).png)


* 2 Forma Normal:

![2FN](assets/FN-2.png)

![2FN](assets/FN-2(2).png)


* 3 Forma Normal:

![3FN](assets/FN-3.png)



