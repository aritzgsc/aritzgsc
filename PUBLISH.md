# Publicar el nuevo perfil de GitHub

El repositorio especial de perfil ya existe: [`aritzgsc/aritzgsc`](https://github.com/aritzgsc/aritzgsc). Es público y utiliza la rama `main`. No crees otro repositorio.

## Qué tienes que copiar

Este paquete contiene exclusivamente la nueva parte de GitHub. En el repositorio `aritzgsc/aritzgsc`:

1. Sustituye el `README.md` de la raíz por el `README.md` de este paquete.
2. Sustituye el contenido del directorio `assets/` por el directorio `assets/` incluido aquí. El README nuevo solo utiliza los recursos de esa carpeta.
3. Revisa el diff antes de hacer commit. No hace falta instalar dependencias, compilar nada ni añadir workflows.
4. Haz commit y push desde tu equipo cuando hayas revisado el resultado.
5. Abre `https://github.com/aritzgsc` y comprueba las imágenes, enlaces y animaciones.

## Estructura que debe quedar en GitHub

```text
aritzgsc/
├── README.md
└── assets/
    ├── hero-animated.svg
    ├── divider-animated.svg
    ├── project-opencode.svg
    ├── project-ikea.svg
    ├── project-deustocommerce.svg
    ├── project-remotejobs.svg
    ├── project-deustotrips.svg
    ├── project-elroble.svg
    ├── focus-dark.svg
    ├── workflow-animated.svg
    ├── community.svg
    ├── footer-animated.svg
    ├── social-preview.svg
    └── social-preview.png
```

## Imagen de vista previa del repositorio

Opcionalmente, puedes configurar la imagen social del repositorio especial:

1. Abre `aritzgsc/aritzgsc`.
2. Entra en **Settings → General → Social preview**.
3. Pulsa **Edit** y sube `assets/social-preview.png`.
4. Guarda los cambios.

La imagen no sustituye al README: se utiliza al compartir el enlace del repositorio.

## Notas importantes

- Los SVG son ilustraciones originales para este perfil. Toman como referencia la paleta y el lenguaje gráfico de Quemando Tokens, pero no reutilizan su logotipo ni sus ilustraciones.
- Las animaciones están integradas en SVG: no hay JavaScript, contadores, estadísticas inventadas ni servicios de terceros necesarios para mostrar el perfil.
- Las seis tarjetas enlazan a los repositorios reales. Los proyectos académicos de equipo se identifican como tales.
- El portfolio personal no se presenta como publicado; no se incluye una URL de demo que no haya sido verificada.
- No he realizado cambios en tu cuenta ni he hecho push. La publicación final la haces tú tras revisar el contenido.
