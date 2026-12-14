
# Sistema de Control de Rescate y Adopción Animal

## Descripción
Prototipo estructural de un sistema web para gestionar
el registro y seguimiento de animales rescatados.

## Tecnologías
- HTML5
- Etiquetas semánticas
- Formularios HTML
- Tablas HTML

## Estructura del proyecto
- index.html: página principal.
- reportar.html: formulario de registro.
- rescates.html: listado de casos.
- assets/img/: recursos gráficos.

## Navegación
Las tres páginas se encuentran interconectadas
mediante enlaces HTML.

## Autor
Karla Salome Enriquez Hinojosa

## Actividad
Actividad #3: Proyecto Práctico - Maquetación Estructural del Sistema de Rescate (HTML5)
Desarrollo de Sistemas Informáticos.

## Estructura del proyecto

El proyecto está compuesto por tres páginas HTML5 interconectadas:

- **index.html:** página principal del sistema de rescate y adopción animal.
- **reportar.html:** formulario para registrar nuevos animales rescatados.
- **rescates.html:** tabla para consultar los casos registrados.

### Tecnologías utilizadas

- HTML5.
- Etiquetas semánticas.
- Formularios HTML con validación.
- Tablas para presentar información.

### Objetivo

Desarrollar un prototipo estructural web para organizar y consultar información de animales rescatados.


## Diseño Sistema - Librería de componentes UI

### Descripción
Librería de componentes reutilizables desarrollada con HTML5 y CSS3 puro para el Sistema de Rescate y Adopción Animal.

### Estructura
```text
ui-kit/
├── index.html
└── style.css
```

### Componentes disponibles

**1. Botones**
- `.button-primary`: botón de acción principal.
- `.button-secondary`: botón de acción secundaria.
- `.button-danger`: botón para acciones de peligro.
- `.button:hover` y `.button:focus`: estados de interacción.

**2. Formularios**
- Campos `input` para ingresar información.
- Listas `select` para seleccionar opciones.
- Estilos de enfoque mediante `:focus`.

**3. Tarjetas**
- `.animal-card`: contenedor para mostrar información de animales.
- Utiliza sombras y bordes redondeados.

**4. Alertas**
- `.alert-high`: urgencia alta.
- `.alert-medium`: urgencia media.
- `.alert-low`: urgencia baja.

### Guía de uso
Para visualizar los componentes, abre el archivo `ui-kit/index.html` en un navegador web.

La hoja de estilos `style.css` contiene las clases reutilizables y debe permanecer vinculada al documento HTML mediante:

```html
<link rel="stylesheet" href="style.css">
```

Para utilizar los componentes, agrega las clases CSS correspondientes a los elementos HTML.

### Tecnologías utilizadas
- HTML5.
- CSS3.
- Variables CSS.
- Diseño adaptable mediante Media Queries.

### Consideraciones
Los componentes son demostrativos y están diseñados para reutilizarse en las interfaces del sistema.
