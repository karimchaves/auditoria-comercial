# Panel de auditoría comercial

Panel ejecutivo de una sola página con los resultados de la primera revisión comercial de los
cinco perfiles.

**Sitio publicado:** <https://karimchaves.github.io/auditoria-comercial/>

## Contenido

| Archivo | Para qué |
|---|---|
| `index.html` | El panel completo. Todo el CSS y el JavaScript van embebidos; no tiene dependencias externas ni llamadas de red. |
| `GUIA_VISUALIZACION.md` | Cómo abrir y compartir el panel paso a paso. |

## Cómo se publica

El sitio se despliega en GitHub Pages con el workflow `.github/workflows/pages.yml`, que publica
la raíz de este repositorio en cada `push` a `main`.

Este repositorio es el espejo público del panel. La copia de trabajo vive en el repositorio
privado `karimchaves/Karim`, en `prototipo/panel_auditoria_sami/`.

## Aviso

El panel contiene datos operativos internos (nombres de perfiles, identificadores de
conversaciones y hallazgos). Este sitio es público: cualquiera con el enlace puede verlo.
