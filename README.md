Descripción del Proyecto SGIP (Sistema de Gestión de Inventario para Prefabricados)
El script que has desarrollado es un sistema completo de gestión de inventario, diseñado con una arquitectura modular basada en la Programación Orientada a Objetos (POO). Separa la lógica de negocio (el Core) de la interfaz de usuario, garantizando que las reglas de negocio sean robustas e independientes del modo en que interactúa el usuario.

I. Módulo Core (Lógica de Negocio)
Esta sección contiene las clases que definen las reglas y operaciones del inventario, cumpliendo con principios de diseño limpio (como SOLID).

Clase Producto:

Función: Actúa como el molde para cada artículo de inventario, guardando el SKU, Nombre y la cantidad de Stock.

Validación: Garantiza que los productos se creen con información básica (SKU y Nombre) y que el stock inicial nunca sea negativo.

Clase ValidadorInventario:

Función: Su única tarea es verificar las condiciones de las operaciones de stock.

Validación: Se utiliza para confirmar que las cantidades a ingresar o despachar son positivas, y, crucialmente, que existe suficiente stock antes de permitir un despacho.

Clase GestorInventario:

Función: Es el cerebro del sistema. Maneja la colección de todos los productos (simulando una base de datos con un diccionario) y ejecuta todas las operaciones de negocio.

Operaciones:

ingresar_producto / ingresar_stock: Añade nuevos productos o suma existencias a uno ya existente.

despachar_productos: Reduce el stock, siempre pasando por el ValidadorInventario.

modificar_producto_detalles: Permite cambiar el nombre del producto (función de "actualizar").

eliminar_producto: Elimina permanentemente un producto del inventario.

Alerta de Stock Mínimo: Implementa la regla clave del negocio: si el stock es igual o menor a 10, muestra un mensaje de alerta solicitando reabastecimiento.

II. Interfaz de Consola (Menús)
El script provee una interfaz de texto interactiva que guía al usuario a través del flujo de gestión:

Menú Principal: Ofrece opciones claras:

Crear un Nuevo Producto.

Ver el Inventario completo.

Buscar Producto y Operar (Punto Central del Flujo).

Salir.

Flujo de Operación Centralizada (Opción 2):

El usuario primero busca un producto por SKU.

Si se encuentra, el sistema inmediatamente muestra su stock actual y cualquier alerta de stock bajo aplicable.

Luego, presenta un submenú donde el usuario puede ejecutar cualquiera de las siguientes acciones en ese producto específico:

Ingresar Stock.

Despachar Stock.

Modificar (Actualizar) Nombre/Detalles.

Eliminar Producto.