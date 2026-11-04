# Actualizar el perfil de GitHub

El repositorio especial **ya existe**: [`aritzgsc/aritzgsc`](https://github.com/aritzgsc/aritzgsc). Se ha comprobado que es público y que su rama por defecto es `main`. **No crees otro repositorio.**

## Qué hacer

1. Abre el repositorio `aritzgsc/aritzgsc` en GitHub o clónalo localmente.
2. Sustituye el `README.md` de la raíz por el `README.md` de esta carpeta (`01_GITHUB_PROFILE/`).
3. Copia los nueve archivos de `01_GITHUB_PROFILE/assets/` al directorio `assets/` que ya existe en el repositorio. No los pongas dentro de una carpeta anidada.
4. Conserva inicialmente los archivos antiguos que ya estuvieran en `assets/`; el nuevo README no los utiliza. Puedes retirarlos más adelante si quieres limpiar el repositorio.
5. Revisa el diff y confirma que solo cambian el README y los recursos visuales. Después haz commit y push desde tu equipo.
6. Abre `https://github.com/aritzgsc` y comprueba que la animación, las seis tarjetas y los diagramas aparecen correctamente.

## Estructura que utiliza el README

```text
aritzgsc/
├── README.md
└── assets/
    ├── hero-loop.gif
    ├── systems-signal.svg
    ├── build-loop.svg
    ├── project-opencode.svg
    ├── project-ikea.svg
    ├── project-deustocommerce.svg
    ├── project-remotejobs.svg
    ├── project-deustotrips.svg
    └── project-elroble.svg
```

## Cómo está construido

- `hero-loop.gif`: cabecera animada propia, en bucle, sin llamadas a servicios externos.
- `systems-signal.svg` y `build-loop.svg`: diagramas vectoriales con animación SVG integrada.
- `project-*.svg`: seis ilustraciones vectoriales originales, una por proyecto; son diagramas conceptuales, no capturas de productos.
- No hay contadores, estadísticas inventadas, barras de nivel, APIs externas, JavaScript ni pasos de compilación.

No publiques el ZIP completo del kit dentro del repositorio de perfil. Solo el README y los recursos listados.
