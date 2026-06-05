
## EJERCICIOS PARA DOMINAR JAVASCRIPT


Enunciado 1: Una tienda de café requiere automatizar la generación de sus tickets de venta. Para ello, se deben declarar las variables producto, precioUnitario y cantidad. A partir de dichas variables, se deberá calcular el costo total mediante una operación matemática. Finalmente, utilice un template literal para mostrar un resumen del pedido que incluya el costo total calculado.

Ejemplo de salida esperada:

Pedido: 3 unidades de "Café Express".
Total a pagar: $12000


```
const producto = "Café Express";
const precioUnitario = 4000;
const cantidad = 3;
const precioTotal = precioUnitario * cantidad 
 // Pedido: 3 unidades de "Café Express".
console.log(`Pedido: ${cantidad} unidades de "${producto}".`);    // Alt+96-> Backtics
 // Total a pagar: $12000
console.log(`Total a pagar: $${precioTotal}`);
```
 
Ejercicio 2:  Modificar el ejercicio anterior para usar el concepto de funciones.


```
 const producto = "Café Express";
 const precioUnitario = 4000.00;
 const cantidad = 3;
 const precioTotal = precioUnitario * cantidad;
 
 function mostrarPedido() {
       console.log(`Pedido: ${cantidad} unidades de "${producto}".`);    
 }

  function totalPagar() {
        console.log(`Total a pagar: $${precioTotal.toFixed(2)}`);

  }

 mostrarPedido();
 totalPagar();
```
 

