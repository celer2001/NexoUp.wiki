# Documentación del Proyecto

## Historias de Usuario

### Registro de usuario
Permite que un usuario cree una cuenta en el sistema ingresando sus datos personales.

### Gestión de clientes
Permite registrar, consultar, modificar y eliminar clientes.

### Facturación
Permite generar facturas asociadas a clientes y productos.

### Gestión de productos
Permite registrar, modificar y consultar productos.

### Proveedores
Permite administrar la información de los proveedores.

### Generar presupuestos
Permite crear presupuestos para los clientes.

### Control de flujo de dinero
Permite registrar ingresos y egresos del negocio.

### Lectura de código
Permite leer códigos para agilizar el registro de productos.

## Diagramas

- Casos de Uso
- Diagrama de Clases
- Diagrama de Secuencia

## API REST

# API REST - NexoUp
# Registro de usuario

# Registrar usuario 

POST/usuarios

body:
{
"nombre": "Mario",
"apellido": "Bonaranse",
"correo": "mario@gmail.com",
"nombreNegocio": "San Expedito",
"tipoNegocio": "almacen",
"contraseña": "1234",
"confirmarContraseña": "1234" 
}
Respuesta:
{
"mensaje": "Usuario registrado" 
}

# Login

## Iniciar sesion 
POST /login

Body:
{
"correo": "Mario@gmail.com",
“password": "1234"
} 
 # Registrar usuario 
# Login
# Ventas
# Gestión de ventas
# Presupuestos
# Gestion de stock
# Historial de movimientos 
# Cuentas corrientes
# Clientes 
# Proveedores 


# Ventas

## Registrar venta
POST /ventas

Body:
{
 "fecha": "2026-05-10",
 "metodoPago": "efectivo"
 "monto": 8500,
 "productos": [
   {
     "producto": "Coca Cola",
     "cantidad": 2,
     "precio": 1500,
     "subtotal": 3000
   },
   {
     "producto": "Pan",
     "precio": 500,
     "subtotal": 500
   }
 ]
}

Respuesta:
{
 "mensaje": "Venta registrada "
}

## Obtener ventas
GET /ventas

Respuesta:
[
 {
   "id": 1,
   "fecha": "2026-05-10",
   "total": 8500
 }
]

## Escanear producto
GET /productos

Respuesta:
[
 {
   "codigo": "001",
   "nombre": "Coca Cola",
   "precio": 1500
 }
]

## Generar comprobante
GET /ventas/{id}/comprobante

Respuesta:
{
 "mensaje": "Comprobante generado"
}
# Presupuestos

## Generar presupuesto
POST /presupuestos

Body:
{
 "fechaEmision": "2026-05-10",
 "fechaVencimiento": "2026-05-20",
 "productos": [
   {
     "producto": "Arroz",
     "cantidad": 2,
     "precioUnitario": 1200,
     "subtotal": 2400
   },
   {
     "producto": "Azúcar",
     "cantidad": 1,
     "precioUnitario": 900,
     "subtotal": 900
   }
 ],
“subtotal”: 
 "total": 3300
}

Respuesta:
{
 "mensaje": "Presupuesto generado "
}

## Obtener presupuestos
GET /presupuestos

Respuesta:
[
 {
   "id": 1,
   "cliente": "Juan Perez",
   "total": 3300
 }
]
# Stock

## Registrar producto
POST /productos

Body:
{
"nombre": "Pritty",
 "codigo": "M-202",
 "cantidad": 24,
 "proveedor": "Tini",
 "precio": 50.000 
}

Respuesta:
{
"mensaje": "Producto registrado "
}

## Obtener productos
GET /productos

[ {  
"producto": “Pritty",
 "codigo": "M-202",
 "precioUnitario": 50.000,
 "stockDisponible": 24, 
"proveedor": "Tini" } 
] 

## Actualizar stock
PUT /productos/{id}/stock

Body:
{
"cantidad":30
}

Respuesta:
{
"mensaje": "Stock actualizado"
}

## Obtener productos con bajo stock
GET /productos/bajo-stock

Respuesta:
[
{ "producto": "Harina 0000",
 "stockDisponible": 3 } 
] 
# Gestión de ventas

## Obtener movimientos financieros
GET /movimientos

Respuesta:
[
  {
    "fecha": "2026-05-10",
    "tipo": "ingreso",
    "cantidad": 8500
  },
  {
    "fecha": "2026-05-10",
    "tipo": "egreso",
    "cantidad": 2000
  }
]

## Filtrar movimientos por fecha
GET /movimientos?fecha=2026-05-10

Respuesta:
[
  {
    "fecha": "2026-05-10",
    "cantidad": 8500
  }
]

## Filtrar movimientos por semana
GET /movimientos?semana=2

Respuesta:
[
  {
    "fecha": "2026-05-08",
    "cantidad": 12000
  }
]

## Filtrar movimientos por mes
GET /movimientos?mes=5

Respuesta:
[
  {
    "fecha": "2026-05-01",
    "cantidad": 50000
  }
]

## Obtener ingresos
GET /movimientos/ingresos

Response:
[
  {
    "fecha": "2026-05-10",
    "cantidad": 8500
  }
]

## Obtener egresos
GET /movimientos/egresos

Respuesta:
[
  {
    "fecha": "2026-05-10",
    "cantidad": 2000
  }
]

## Obtener neto
GET /movimientos/neto

Respuesta:
{
  "neto": 6500
}

## Exportar movimientos en PDF
GET /movimientos/exportar/pdf

Respuesta:
{
  "mensaje": "PDF creado "
}
#Historial de movimiento
GET /movimientos 
[ { 
 "fechaHora": "2024-05-15T14:30:00",
 "tipo": "INGRESO", 
"descripcion": "Venta minorista",
 "categoria": "MOSTRADOR", 
"monto": 15500.00 }
 ] 
GET /movimientos/exportar 
Respuesta:
{
  “reporte exportado”
}
GET /movimientos 
# Cuentas corrientes

## Obtener deudas con proveedores
GET /cuentas-corrientes/proveedores

Respuesta:
[
  {
    "id": 1,
    "proveedor": "Distribuidora Central",
    "detalle": "Compra de bebidas",
    "monto": 25000,
    "fechaVencimiento": "2026-05-20"
  }
]

## Obtener deudas con clientes
GET /cuentas-corrientes/clientes

Respuesta:
[
  {
    "id": 1,
    "cliente": "Juan Perez",
    "detalle": "Compra fiada",
    "monto": 12000,
    "fechaVencimiento": "2026-05-25"
  }
]

## Registrar pago a proveedor
POST /cuentas-corrientes/proveedores/{id}/pago

Body:
{
  "monto": 10000,
  "metodoPago": "efectivo"
}

Respuesta:
{
  "mensaje": "Pago registrado "
}

## Registrar pago de cliente
POST /cuentas-corrientes/clientes/{id}/pago

Body:
{
  "monto": 5000,
  "metodoPago": "transferencia"
}

Respuesta:
{
  "mensaje": "Pago recibido correctamente"
}

## Buscar proveedor con deuda
GET /cuentas-corrientes/proveedores?nombre=central

Respuesta:
[
  {
    "id": 1,
    "proveedor": "Distribuidora Central",
    "monto": 25000
  }
]

## Buscar cliente con deuda
GET /cuentas-corrientes/clientes?nombre=juan

Respuesta:
[
  {
    "id": 1,
    "cliente": "Juan Perez",
    "monto": 12000
  }
]
# Clientes

## Registrar cliente
POST /clientes

Body:
{
  "nombre": "Juan Perez",
  "telefono": "3571555555",
  "limiteCuenta": 50000,
  "estado": "activo"
}

Respuesta:
{
  "mensaje": "Cliente registrado "
}

## Obtener clientes
GET /clientes

Respuesta:
[
  {
    "id": 1,
    "nombre": "Juan Perez",
    "telefono": "3571555555",
    "limiteCuenta": 50000,
    "estado": "activo"
  }
]

## Buscar cliente
GET /clientes?nombre=juan

Respuesta:
[
  {
    "id": 1,
    "nombre": "Juan Perez",
    "telefono": "3571555555"
  }
]

## Obtener cliente por ID
GET /clientes/{id}

Respuesta:
{
  "id": 1,
  "nombre": "Juan Perez",
  "telefono": "3571555555",
  "limiteCuenta": 50000,
  "estado": "activo"
}

## Editar cliente
PUT /clientes/{id}

Body:
{
  "nombre": "Juan Perez",
  "telefono": "3571666666",
  "limiteCuenta": 70000,
  "estado": "activo"
}

Respuesta:
{
  "mensaje": "Cliente actualizado "
}

## Eliminar cliente
DELETE /clientes/{id}

Respuesta:
{
  "mensaje": "Cliente eliminado "
}
# Proveedores

## Registrar proveedor
POST /proveedores

Body:
{
  "nombre": "Distribuidora Central",
  "telefono": "3571555555",
  "categoria": "Bebidas",
  "estado": "activo"
}

Respuesta:
{
  "mensaje": "Proveedor registrado correctamente"
}

## Obtener proveedores
GET /proveedores

Respuesta:
[
  {
    "id": 1,
    "nombre": "Distribuidora Central",
    "telefono": "3571555555",
    "categoria": "Bebidas",
    "estado": "activo"
  }
]

## Buscar proveedor
GET /proveedores?nombre=central

Respuesta:
[
  {
    "id": 1,
    "nombre": "Distribuidora Central"
  }
]

## Obtener proveedor por ID
GET /proveedores/{id}

Respuesta:
{
  "id": 1,
  "nombre": "Distribuidora Central",
  "telefono": "3571555555",
  "categoria": "Bebidas",
  "estado": "activo"
}

## Editar proveedor
PUT /proveedores/{id}

Body:
{
  "nombre": "Distribuidora Central",
  "telefono": "3571666666",
  "categoria": "Bebidas",
  "estado": "activo"
}

Respuesta:
{
  "mensaje": "Proveedor actualizado correctamente"
}

## Eliminar proveedor
DELETE /proveedores/{id}

Respuesta:
{
  "mensaje": "Proveedor eliminado correctamente"
}

## Mockups

## Pantalla de crear cuenta 
<img width="677" height="451" alt="image" src="https://github.com/user-attachments/assets/a43ff0d1-fd8d-4a39-9bd0-951db8187253" />

## Pantalla de inicio de sesion 

<img width="671" height="429" alt="image" src="https://github.com/user-attachments/assets/af348f52-82d1-4b7f-bd73-68ac2634be6d" />

## Pantalla de menu

<img width="673" height="462" alt="image" src="https://github.com/user-attachments/assets/4ce6274a-17c5-480a-a9db-a6e2858f5489" />

## Pantalla de venta 

<img width="671" height="456" alt="image" src="https://github.com/user-attachments/assets/90b1d4a2-ee9a-43b5-9541-bc07c677d873" />

## Pantalla de presupuesto

<img width="671" height="446" alt="image" src="https://github.com/user-attachments/assets/15dadc89-0461-4520-9f70-df32cd15c23d" />

## Pantalla de Gestion de venta

<img width="670" height="446" alt="image" src="https://github.com/user-attachments/assets/f7f8045e-64e5-412f-bafc-4cd32dfb995f" />

## Pantalla de Gestion de stock

<img width="689" height="440" alt="image" src="https://github.com/user-attachments/assets/08cebaff-096d-4049-a9f1-8618c7f25111" />

## Pantalla de Gestion de Historial de movimiento

<img width="683" height="451" alt="image" src="https://github.com/user-attachments/assets/d6f8ef31-c15f-4392-97ec-cc17be7b6edf" />

## Pantalla de Gestion de Cuenta corriente 

<img width="676" height="442" alt="image" src="https://github.com/user-attachments/assets/319a87c0-827e-46c7-ace6-deb7ec32b507" />

## Pantalla de Clientes

<img width="680" height="447" alt="image" src="https://github.com/user-attachments/assets/9148cc1b-e570-430c-948b-f7e63730024f" />

## Pantalla de proveedores

<img width="672" height="437" alt="image" src="https://github.com/user-attachments/assets/b74604bc-5658-4918-bd2f-1eb3407c27f3" />




