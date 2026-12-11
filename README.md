# Pixel Code — sitio oficial

Proyecto estático, sin dependencias ni proceso de compilación. El contenido está en `public/`.

## Probar localmente
Abrí `public/index.html` en el navegador, o ejecutá `python -m http.server 8000 --directory public` y visitá http://localhost:8000.

## Configurar contacto
Editá `public/config.js` con el número de WhatsApp (formato internacional, solo dígitos), usuario real de Instagram y correo de contacto. Los enlaces sin configurar se ocultan. El formulario genera una consulta que se puede copiar y, si se configuró WhatsApp o correo, abre esa aplicación para que el visitante la envíe. No usa backend, no almacena datos y no confirma envíos.

## Publicar con GitHub y Vercel
1. Creá un repositorio `pixel-code` en GitHub y subí el contenido de este proyecto (carpeta `public` y README) a la raíz, no el ZIP.
2. En Vercel elegí Add New > Project e importá el repositorio.
3. Seleccioná Framework Preset: Other. Dejá el Build Command vacío, Root Directory en `.` y Output Directory en `public` (o dejá que Vercel lo detecte).
4. Deploy. Para cambios posteriores, hacé commit/push a la rama de producción vinculada.

## Contenido
- `public/index.html`: sitio principal.
- `public/styles.css`: diseño adaptable y animaciones.
- `public/app.js`: navegación, partículas y formulario.
- `public/config.js`: datos de contacto.
- `public/demos/`: tres conceptos navegables, explícitamente ficticios. El catálogo simula un carrito, sin pagos reales.
- `public/assets/`: logo e icono de Pixel Code.

Los precios y datos de contacto quedan pendientes de confirmación. No hay dominio registrado ni despliegue efectuado desde este proyecto.
