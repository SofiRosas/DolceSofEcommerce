# Dolce-Sof-a---Ecommerce
Tienda online para una pastelería, desarrollada como proyecto integrador. Permite explorar productos, armar un carrito y registrar pedidos. Incluye un panel de administración para consultar pedidos y gestionar el inventario.

## Tecnologías
- PHP
- MySQL
- HTML y CSS
- Bootstrap

## Funcionalidades
- Catálogo de productos
- Carrito de compras
- Compras como invitado
- Registro de pedidos con retiro o delivery por zonas
- Control de inventario
- Panel de administración con acceso restringido
- Consulta, actualización de estado y eliminación de pedidos

## Ejecución local
1. Instalá XAMPP e iniciá Apache y MySQL.
2. Copiá el proyecto dentro de la carpeta `htdocs`.
3. Creá la base de datos `dolcesofia` en phpMyAdmin.
4. Importá los archivos SQL incluidos, según las instrucciones de cada archivo.
5. Revisá la configuración de conexión en `conectar.php`.
6. Abrí `http://localhost/DolceSofia/` en el navegador.

## Nota
El catálogo se define actualmente en `catalogo_datos.php`. Los pedidos y el inventario se gestionan en MySQL. El sistema registra pagos en efectivo o por transferencia, pero no procesa pagos automáticos en línea.

Proyecto académico. No usar con datos reales sin configurar y revisar previamente la seguridad y el entorno de producción.
