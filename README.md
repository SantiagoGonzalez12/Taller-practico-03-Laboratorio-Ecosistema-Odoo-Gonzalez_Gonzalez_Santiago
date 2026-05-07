# Taller práctico 03: Laboratorio: Ecosistema Odoo
## Fase 1: Integración de Módulos
Teníamos previamente instalados las aplicaciones Inventario (Inventory) y Facturación (Invoicing) por lo que para esta primera fase he empezado importando la base de datos de clientes [clientes_mock.csv](clientes_mock.csv) con la aplicación Ventas siguiendo la ruta _Ventas > Pedidos > Clientes_ y con la herramienta _Importar registros_. 


Luego he creado un producto de tipo "Almacenable", es decir, físico, para posteriormente crear un presupuesto para un cliente. He rellenado todos los datos necesarios para completar el pedido y le he enviado un presupuesto.
![pedidoPedroSanchez](imagenes\pedidoPedroSanchez.png)

He creado una [factura](pdf\facturas\INV_2026_00001.pdf) para el pedido

## Fase 2: Elaboración de Informes
Aquí vamos a editar los presupuestos para que tengan un texto de protección de datos específico y el CIF de la empresa destacado en rojo. 
Para ello he modificado la plantilla XML original utilizando el motor de plantillas de Odoo (QWeb).

Primero, al tener el Modo Desarrollador activo, fui a _Ajustes > Técnico > Interfaz de Usuario > Vistas (Views)_. 
Despues, en la caja de búsqueda, filtré por Clave (Key) y busqué _sale.report_saleorder_document_. ![busquedaClave](imagenes\busquedaClave.png)

He añadido el código para cambiar la factura justo antes de _<div class="page">_
```
  <div class="row mt32 mb32" id="legal_warning">
    <div class="col-12">
        <p style="color: red; font-weight: bold; border-top: 1px solid black; padding-top: 10px;">
            Atención: Este documento vinculante está sujeto a las condiciones generales de venta de DAM/DAW S.L. (CIF: B-12345678).
        </p>
        <p class="text-muted" style="font-size: 10px; text-align: justify;">
            Protección de datos: En cumplimiento de la Ley Orgánica 3/2018 y el RGPD europeo, le informamos que sus datos serán tratados de forma estrictamente confidencial. Puede ejercer sus derechos ARCO dirigiéndose a nuestro DPO.
        </p>
    </div>
  </div>
```
