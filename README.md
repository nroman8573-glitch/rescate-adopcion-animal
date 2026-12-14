# UI Kit - Sistema de Control de Rescate y Adopción Animal

Biblioteca de componentes visuales reutilizables hecha con **CSS3 puro** (sin frameworks). Es la base visual del sistema de control de rescates y adopciones animales.

**Autora:** Nataly Ariana Roman Guerrero
**Asignatura:** Desarrollo de Sistemas Informáticos, Universidad Técnica de Manabí

## Archivos

| Archivo | Función |
|---|---|
| `style.css` | Variables, estilos base y todos los componentes |
| `index.html` | Página de demostración de los componentes |
| `README.md` | Esta guía de uso |

## Cómo usarlo

1. Copia `style.css` a tu proyecto.
2. Enlázalo en el `<head>` de tu página:

```html
<link rel="stylesheet" href="style.css">
```

3. Agrega las clases de cada componente a tus etiquetas HTML.

## Variables del Design System

Todas están en `:root` dentro de `style.css`. Para cambiar la línea gráfica, modifica solo estos valores.

| Variable | Uso | Valor |
|---|---|---|
| `--color-primary` | Color principal (verde del refugio) | `#1e7b4f` |
| `--color-secondary` | Acciones secundarias y estados | `#4a5560` |
| `--color-success` | Éxito, urgencia baja | `#2f9e44` |
| `--color-error` | Error, peligro, urgencia alta | `#c62828` |
| `--color-warning` | Advertencia, urgencia media, foco | `#f2a900` |

También hay variables de tipografía (`--font-base`), espaciado (`--space-1` a `--space-4`), bordes (`--radius`) y sombras (`--shadow`).

## Componentes

### Botones

Usa siempre la clase base `btn` junto con una variante.

```html
<button type="button" class="btn btn-primary">Registrar rescate</button>
<button type="button" class="btn btn-secondary">Ver detalles</button>
<button type="button" class="btn btn-danger">Eliminar caso</button>
<button type="button" class="btn btn-primary btn-outline">Contorno</button>
```

| Clase | Efecto |
|---|---|
| `btn-primary` | Acción principal |
| `btn-secondary` | Acción secundaria |
| `btn-danger` | Acción destructiva |
| `btn-outline` | Versión con solo borde (se combina con una variante) |

Estados: `:hover` oscurece el color, `:focus-visible` muestra un anillo ámbar para navegación con teclado y el atributo `disabled` lo deshabilita.

### Formularios

```html
<div class="form-group">
  <label class="form-label" for="nombre">Nombre provisional</label>
  <input class="form-control" type="text" id="nombre" name="nombre" required>
</div>

<div class="form-group">
  <label class="form-label" for="categoria">Categoría</label>
  <select class="form-control" id="categoria" name="categoria">
    <option value="">Seleccione una categoría</option>
    <option value="perros">Perros</option>
  </select>
</div>
```

- `form-group`: separa cada campo.
- `form-label`: etiqueta; enlázala siempre con `for` y el `id` del campo.
- `form-control`: sirve para `input` y `select`. Al recibir el foco, el borde cambia a verde y aparece un halo.

### Tarjetas

```html
<article class="card">
  <div class="card-header">
    <h3 class="card-title">R-001 Perro herido en la vía</h3>
    <span class="badge badge-alta">Alta</span>
  </div>
  <p class="card-meta">Perros · Ingreso: 2026-10-20</p>
  <p class="card-body">Descripción del caso.</p>
  <div class="card-footer">
    <span class="badge badge-estado">En tratamiento</span>
    <button type="button" class="btn btn-secondary">Ver caso</button>
  </div>
</article>
```

Para varias tarjetas, colócalas dentro de un contenedor `<div class="grid">`: se acomodan solas según el ancho de la pantalla.

### Badges

| Clase | Significado | Color |
|---|---|---|
| `badge-alta` | Urgencia alta | Rojo |
| `badge-media` | Urgencia media | Ámbar |
| `badge-baja` | Urgencia baja | Verde |
| `badge-estado` | Estado del caso (rescatado, en tratamiento) | Gris |
| `badge-adoptado` | Caso adoptado | Verde corporativo |

Siempre se escribe `badge` más una variante, por ejemplo `class="badge badge-alta"`.

## Accesibilidad y adaptabilidad

- Estados de foco visibles para navegación con teclado.
- Etiquetas `label` asociadas a cada campo.
- Texto oscuro sobre el badge ámbar para mantener el contraste.
- Se respeta `prefers-reduced-motion` para quienes reducen las animaciones.
- Diseño adaptable: la cuadrícula `grid` se ajusta sola y en pantallas pequeñas los botones ocupan todo el ancho.

## Control de versiones

El trabajo se desarrolló en la rama `feature/ui-kit` y se fusionó en `develop` siguiendo Gitflow.
