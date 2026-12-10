# Cómo visualizar el panel

El panel es **un solo archivo** (`index.html`) que ya trae todo dentro (estilos y código), así
que no necesita instalar nada.

**Enlace público para compartir: <https://karimchaves.github.io/auditoria-comercial/>**

---

## Por qué no se ve al hacer clic en el archivo dentro de GitHub

GitHub muestra el **código fuente** del HTML, nunca lo ejecuta. Eso es normal. Para ver la
página hay que abrirla de una de estas formas.

---

## Forma 1: el enlace de GitHub Pages (la buena para compartir)

Abre <https://karimchaves.github.io/auditoria-comercial/> en cualquier navegador, celular o
computador. Funciona sin instalar nada y sin iniciar sesión. Es el enlace que se envía por
WhatsApp o correo a otras personas.

Se actualiza solo: cada vez que se sube un `index.html` nuevo, GitHub lo republica en 1-2
minutos.

**Dónde encontrar el enlace dentro de GitHub:** repositorio `auditoria-comercial` →
**Settings** → **Pages**. Arriba aparece *"Your site is live at …"*.

**Si dice "Site not found":** entra a **Actions** y revisa que el workflow **Publicar panel**
tenga un check verde. Si está en rojo, ábrelo y mira el paso que falló.

---

## Forma 2: descargar y abrir en el computador

1. En GitHub, abre `index.html`.
2. Pulsa el botón de descarga (**Download raw file**), arriba a la derecha del archivo.
3. Abre el archivo descargado con doble clic.

Ventajas: funciona sin internet y sin publicar nada.
Límites: hay que volver a descargarlo para ver cambios, y los botones **"Copiar identificador"**
pueden no funcionar en algunos navegadores al abrir el archivo local.

---

## Forma 3: vista previa rápida desde el código

Este repositorio es público, así que sirve para mirar el panel sin pasar por Pages:

```
https://raw.githack.com/karimchaves/auditoria-comercial/main/index.html
```

O pegar el enlace del archivo en <https://htmlpreview.github.io/>.

---

## Errores comunes

**"Veo código con colores en vez de la página."**
Estás en la vista normal de GitHub. Usa la Forma 1 o descarga el archivo.

**"Le doy a Raw y sale texto plano."**
Correcto: GitHub sirve el archivo como texto por seguridad. Para que el navegador lo interprete
hace falta Pages o una vista previa.

**"Cambié el panel y el enlace muestra lo viejo."**
El despliegue tarda 1-2 minutos. Verifica en **Actions** que el último run esté en verde y
recarga con `Ctrl + F5` para saltar la caché.

**"El enlace abre una lista de archivos."**
Funciona igual: haz clic en `index.html`. Para que abra directo el panel, la URL debe terminar
en `/` y el archivo debe llamarse exactamente `index.html` (así está).

**"Quiero compartirlo sin que sea público."**
GitHub Pages es siempre público y sin contraseña. Si el panel debe quedar restringido, hay que
usar otro mecanismo, por ejemplo un enlace temporal.
