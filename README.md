# Steam Wallpaper Collection

Wallpapers animados para **Wallpaper Engine** (Steam Workshop).

## Tecnologías

- **HTML5 + JavaScript + WebGL** - Para interactividad y shaders
- **GLSL** - Shaders de efectos visuales
- **Wallpaper Engine API** - Propiedades configurables

## Estructura del Proyecto

```
steamWallpaper/
├── README.md
├── wallpapers/
│   ├── starfield/           # Estrellas volando (Windows 98 style)
│   │   ├── project.json     # Metadata para Wallpaper Engine
│   │   ├── index.html       # Wallpaper principal (WebGL)
│   │   └── preview.jpg      # Preview para Workshop
│   │
│   └── template/            # Plantilla para nuevos wallpapers
│       ├── project.json
│       └── index.html
│
└── shared/
    └── shaders/             # Shaders reutilizables
```

## Wallpapers Disponibles

| Wallpaper | Descripcion | Estado |
|-----------|-------------|--------|
| **Starfield** | Estrellas volando estilo Windows 98 | Listo |
| 3D Pipes | Tuberias 3D construyendose | Proximo |
| Matrix Rain | Lluvia de caracteres verdes | Proximo |
| Plasma | Efecto plasma colorido | Proximo |

## Como Usar

### Probar localmente (sin Wallpaper Engine)
1. Abre `wallpapers/starfield/index.html` en tu navegador
2. Veras el efecto de estrellas funcionando

### Importar a Wallpaper Engine
1. Abre **Wallpaper Engine**
2. Click en **Editor** (icono de lapices)
3. Arrastra la carpeta `starfield/` al editor
4. O arrastra `index.html` directamente

### Publicar en Workshop
1. En el Editor, ve a **Workshop** > **Preparar para publicar**
2. Llena titulo, descripcion, tags
3. Click en **Publicar**

## Propiedades Configurables

Los usuarios pueden ajustar desde Wallpaper Engine:

| Propiedad | Tipo | Descripcion |
|-----------|------|-------------|
| Star Count | Slider | Cantidad de estrellas (50-300) |
| Speed | Slider | Velocidad de movimiento |
| Star Color | Color | Color de las estrellas |
| Background Color | Color | Color de fondo |

## Crear Nuevo Wallpaper

1. Copia la carpeta `template/` con nuevo nombre
2. Edita `project.json` con titulo y descripcion
3. Modifica `index.html` con tu shader/efecto
4. Agrega `preview.jpg` (imagen de 512x512)

## Recursos

- [Documentacion Wallpaper Engine](https://docs.wallpaperengine.io/)
- [WebGL Fundamentals](https://webglfundamentals.org/)
- [The Book of Shaders](https://thebookofshaders.com/)
- [Shadertoy](https://www.shadertoy.com/) - Inspiracion para shaders

## Autor

**DraKenZaMaNosKe** - [GitHub](https://github.com/DraKenZaMaNosKe)

## Licencia

MIT - Libre para usar y modificar
