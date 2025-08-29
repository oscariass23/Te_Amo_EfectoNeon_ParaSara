# TE AMO💖 - Página Web Romántica

Una página web romántica inspirada en el sitio web original, diseñada para expresar amor y cariño.

## Características

- **Diseño romántico**: Fondo degradado en tonos púrpura y azul
- **Corazón animado**: Emoji de corazón con animación de latido
- **Mensaje principal**: "TE AMO" con efecto de brillo neon
- **Diseño responsive**: Adaptado para móviles y desktop
- **Estructura profesional**: Organización de archivos modular

## Estructura del Proyecto

```
te-amo-efecto-neon/
├── index.html              # Página principal
├── css/
│   └── styles.css          # Estilos CSS
├── js/
│   └── main.js             # JavaScript principal
├── assets/
│   ├── images/
│   │   ├── favicon.ico     # Icono del sitio
│   │   └── heart-icon.png  # Iconos de corazón
│   └── audio/
│       └── background-music.mp3  # Música de fondo
├── docs/
│   └── API.md              # Documentación de la API
├── package.json            # Configuración del proyecto
├── .gitignore              # Archivos a ignorar en Git
└── README.md               # Este archivo
```

## Instalación y Uso

### Opción 1: Uso Directo
1. Clona o descarga este repositorio
2. Agrega un archivo de música en `assets/audio/background-music.mp3`
3. Abre `index.html` en tu navegador

### Opción 2: Con Node.js
1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Inicia el servidor de desarrollo:
   ```bash
   npm start
   ```

## Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Animaciones, gradientes, efectos neon
- **JavaScript**: Funcionalidades interactivas
- **Node.js**: Desarrollo y herramientas (opcional)

## Personalización

### Cambiar el Mensaje
Edita el texto en `index.html`:
```html
<div class="message">TU MENSAJE AQUÍ</div>
```

### Cambiar Colores
Modifica el gradiente en `css/styles.css`:
```css
background: linear-gradient(135deg, #tu-color1 0%, #tu-color2 100%);
```

### Agregar Música
1. Coloca tu archivo de audio en `assets/audio/`
2. Actualiza la referencia en el código

### Agregar Efectos
Edita `js/main.js` para agregar nuevas funcionalidades.

## Scripts Disponibles

- `npm start`: Inicia el servidor de desarrollo
- `npm run build`: Construye el proyecto
- `npm test`: Ejecuta tests (configurar)

## Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

¡Disfruta expresando tu amor con esta página web romántica! 💖
