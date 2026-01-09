🚀 Sistema de Cotizaciones Dinámicas - FST Negocios

Este proyecto permite transformar una fila de Google Sheets en una Landing Page de alto impacto y personalizada para cada cliente de forma automática. Al presionar un botón, se genera un enlace único que muestra una propuesta comercial interactiva con seguimiento de fecha y hora.

✨ Características Principales

Generación Un-Clic: Vinculado directamente a un botón en la hoja de cálculo.

Personalización Dinámica: Saluda al cliente por su nombre y muestra sus datos específicos (RUC, Empresa, Dirección) extraídos del Sheet.

Diseño Innovador: * Interfaz horizontal tipo Dashboard.

Carrusel de imágenes con scroll automático.

Responsive Design (optimizado para móviles).

Automatización de Registro: Guarda automáticamente la fecha y hora de emisión al momento de generar el link.

Psicología de Ventas: Bloques resaltados para ofertas por pago anticipado y botones de llamado a la acción (CTA) para WhatsApp, YouTube y ProInnóvate.

🛠️ Tecnologías Utilizadas

Google Apps Script: Motor de ejecución y lógica del backend.

HTML5 / CSS3: Estructura y diseño de la Landing Page.

JavaScript: Animaciones y manejo de carrusel.

Google Sheets API: Para la extracción de datos en tiempo real.

📋 Estructura de Datos (Google Sheets)

El script espera las siguientes columnas de la A a la M:

Columna,Campo,Descripción
A,id_cotizacion,Identificador único.
B,empresa_cliente,Razón social.
C,RUC_cliente,Número de RUC.
D,nombre_cliente,Nombre del contacto (para el saludo).
E,correo_cliente,Email del cliente.
K,fecha_generacion,(Auto) Fecha y hora de creación.
M,link_cotizacion,(Auto) Enlace a la Landing Page.

🚀 Instalación y Configuración

Preparar el Script:

En Google Sheets, ve a Extensiones > Apps Script.

Crea un archivo llamado Codigo.gs y pega el código de lógica.

Crea un archivo HTML llamado Cotizacion.html y pega el diseño.

Despliegue:

Haz clic en Implementar > Nueva implementación.

Tipo: Aplicación web.

Acceso: Cualquier persona.

Importante: Copia la URL resultante y pégala en la variable WEB_APP_URL dentro de Codigo.gs.

Vincular Botón:

En tu hoja de cálculo, inserta una imagen o dibujo de botón.

Clic derecho > Asignar secuencia de comandos.

Escribe: generarLinksWeb.

📸 Vista Previa del Diseño

La Landing Page incluye:

Cabecera: Logo de FST Negocios a la izquierda, Saludo centrado.

Slider: Imágenes de proyectos o servicios en movimiento.

Datos del Receptor: Cuadrícula con la información legal del cliente.

Banner de Fondos: Resaltado en rojo con emojis de fuego (S/ 650,000).

Cuentas Bancarias: Sección clara para pagos con y sin IGV.

Desarrollado para: FST Negocios SAC

Año: 2026

