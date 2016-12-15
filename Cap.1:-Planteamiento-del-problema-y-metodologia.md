
# PLANTEAMIENTO DEL PROBLEMA.
## Situación problemática.
En la empresa de micro-mercado “BIM” ofrece compras de sus productos vía telefónica y con envió a domicilio, estos se hacen de manera manual haciendo que el registro del pedido demore mucho tiempo al buscar el producto en almacén, como también el monto total a pagar.
## 1.1.2.	Situación deseada.
Hacer que las compras vía telefónica se hagan de manera más rápida y eficiente mediante una aplicación móvil para pedido de productos, llevando el pedido a la ubicación del cliente con seguimiento de pedido y que el propietario del negocio tenga herramienta para el análisis de los datos para la toma de decisiones.
## 1.1.3.	Delimitación de contenido.
## 1.1.3.1.	Productos y categorías. 
La empresa compra distintos tipos de productos, y desea poder ingresar, modificar, eliminar y tener un listado de sus productos con los siguientes datos más principales categoría, nombre, precio, descripción, e imagen. También en cada categoría de producto, su único atributo de las categorías es el nombre.
### 1.1.3.2.	Clientes
Se desea poder obtener una lista de clientes con sus principales datos: nombre, correo, dirección, teléfono y la imagen del cliente. El administrador podrá gestionar los nuevos clientes así también como los clientes ya existentes.
### 1.1.3.3.	Enviadores
Los enviadores son el personal que tiene el Micromercado que hacen el envio de sus pedido vía llamadas telefónicas. La empresa desea poder gestionar todos los datos sus enviadores (nombre, dirección de domicilio, fecha nacimiento, correo, contraseña e imagen del empleado). También se desea tener un listado de sus enviadores.
### 1.1.3.4.	Pedido
En los pedidos que realizan los clientes se guardan la fecha, el cliente, se le asigna un enviador para el pedido, estado del pedido  y se le coloca el monto total del pedido.
### 1.1.3.5.	Análisis de los pedidos de los clientes
Todos los datos de la base de datos son analizados mediante cubos OLAP tomando como medida los pedidos.

## 1.2.	ACTORES.
Los actores que interactuarán con el sistema son:

CÓDIGO	ACTOR	DESCRIPCIÓN
ADM	Administrador	Se encarga de la administración control y supervisión del supermercado. Es el encargado de  subir  todos los datos en el sistema web, para así poder automatizar la operatoria de su negocio y la venta de productos.
CLI	Cliente	Persona que solicita el servicio que ofrece el quiosco,  comprar vía online (por un carrito de compras) ó de compra directa en el lugar.

Tabla 1 Actores del sistema
Fuente: Elaboración propia
