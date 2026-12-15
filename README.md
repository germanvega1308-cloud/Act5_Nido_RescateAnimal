# Nido Animal — biblioteca de componentes UI

Demostración de un sistema de diseño para rescates y adopciones. HTML5 y CSS3 puro, sin frameworks ni dependencias externas.

## Inicio
Abrir `index.html` en el navegador. `style.css` contiene los tokens, el modelo de cajas, los componentes y los puntos de ruptura. La información de los animales es de ejemplo; no existe almacenamiento persistente.

## Componentes
- `.btn` + `.btn-primary`, `.btn-secondary` o `.btn-danger`: acciones con estados hover y focus.
- `.field`: contenedor para etiqueta asociada y control input o select.
- `.card`: ficha de atención con sombra, borde y radio común.
- `.badge` + `.badge-high`, `.badge-medium` o `.badge-low`: urgencia identificada con texto y color.
- `.actions`, `.fields`, `.work-grid`: distribución flexible reutilizable.

## Ejemplo
```html
<button class="btn btn-primary" type="button">Confirmar</button>
<span class="badge badge-high">Alta</span>
```

Los colores se centralizan en `:root`. La interfaz incluye foco visible, enlace de salto, etiquetas asociadas y controles de 44 px de altura mínima. El formulario valida campos obligatorios con HTML y realiza una consulta GET de demostración; Restablecer recupera los valores iniciales. Los botones del catálogo son muestras visuales.

## Control de versiones
Rama de trabajo: `feature/ui-kit`. Integración prevista: `develop`. El repositorio y los commits deben corresponder al trabajo efectivamente registrado por su responsable.
