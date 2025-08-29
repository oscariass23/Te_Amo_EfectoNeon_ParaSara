# API Documentation - TE AMO Efecto Neon

## Descripción
Documentación de la API y funcionalidades del proyecto TE AMO con efectos neon.

## Funciones JavaScript

### `addParticleEffect()`
Agrega efectos de partículas al fondo de la página.

**Parámetros:** Ninguno

**Retorna:** void

**Ejemplo:**
```javascript
addParticleEffect();
```

### `playSound(soundFile)`
Reproduce un archivo de sonido.

**Parámetros:**
- `soundFile` (string): Ruta al archivo de audio

**Retorna:** Promise

**Ejemplo:**
```javascript
playSound('assets/audio/background-music.mp3');
```

## Eventos

### DOMContentLoaded
Se dispara cuando el DOM está completamente cargado.

**Ejemplo:**
```javascript
document.addEventListener('DOMContentLoaded', function() {
    console.log('Página cargada');
});
```

## Clases CSS

### `.heart`
Estilo para el emoji de corazón animado.

### `.message`
Estilo para el mensaje principal "TE AMO".

### `.audio-message`
Estilo para el mensaje de audio.

### `.container`
Contenedor principal de la página.

## Media Queries

### `@media (max-width: 768px)`
Estilos específicos para dispositivos móviles.

## Animaciones

### `@keyframes heartbeat`
Animación de latido para el corazón.

### `@keyframes glow`
Animación de brillo para el texto.
