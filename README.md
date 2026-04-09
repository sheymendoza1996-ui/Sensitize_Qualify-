```markdown
# Infografía Interactiva: Top 5 Hallazgos en Accesibilidad Digital

Infografía web de tipo "lista interactiva" que presenta los 5 hallazgos más importantes del estudio académico *Sensitize and Qualify University Teachers for Digital Accessibility*, extraído del proyecto SHUFFLE.

Este proyecto fue diseñado con un enfoque Mobile First, priorizando la experiencia de usuario (UX) y la accesibilidad visual en entornos educativos digitales.

![HTML5](https://img.shields.io/badge/HTML5-Sem%C3%A1ntico-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3_Vanilla-Interactivo-1572B6?style=flat&logo=css3&logoColor=white)
![No JS](https://img.shields.io/badge/0%25_JavaScript-Puro_CSS-000000?style=flat&logo=javascript&logoColor=white)

---

## 🚀 Características Principales

*   **Cero Dependencias:** Desarrollado exclusivamente con HTML semántico y CSS puro (Vanilla CSS). Sin JavaScript, sin Tailwind, sin Bootstrap.
*   **Efecto de Icono #18:** Animación de desplazamiento donde un semicírculo rota sobre su eje para completar un fondo circular al pasar el ratón (`hover`).
*   **Efecto de Texto #24:** Revelado progresivo de una línea ondulada animada debajo de los títulos, utilizando una imagen SVG codificada en Base64.
*   **Diseño Responsivo (Mobile First):** Áreas táctiles amplias y estructuras flexibles (`flexbox`) que se adaptan perfectamente a dispositivos móviles y pantallas de escritorio.
*   **Paleta Científica:** Utiliza colores HEX institucionales que transmiten rigor y confianza:
    *   Primario (Fondo/Títulos): `#1B3A4B`
    *   Secundario (Acentos/Iconos): `#4A90E2`
    *   Terciario (Fondo general): `#F0F4F8`

---

## 🛠️ Cómo usar

1. Clona o descarga este repositorio.
2. Abre el archivo `index.html` en cualquier navegador moderno.
3. Pasa el cursor (o toca en móvil) sobre los elementos de la lista para ver las animaciones de los iconos y las líneas onduladas.

---

## ⚙️ Personalización (Guía Didáctica)

Dentro del bloque `<style>` del archivo HTML, encontrarás comentarios específicos para modificar la infografía a tu gusto:

### 1. Cambiar la velocidad del semicírculo
Busca la clase `.icono-contenedor::after`. Para hacer que el círculo se complete más rápido o más lento, modifica la propiedad `transition`:
```css
transition: transform 0.4s ease-in-out; /* Cambia 0.4s por 0.8s (lento) o 0.2s (rápido) */
```

### 2. Cambiar el color o la forma de la línea ondulada
Busca la clase `.texto-contenedor h3::after`. La onda actual es un SVG en base64. Para cambiarla:
1. Crea o busca un nuevo SVG (por ejemplo, una onda roja).
2. Pásalo por un codificador Base64 (como *base64encode.org*).
3. Reemplaza la cadena de texto en la propiedad `background-image`:
```css
background-image: url("data:image/svg+xml;base64,AQUÍ_VA_TU_NUEVO_CODIGO_BASE64");
```

---

## 📄 Créditos y Fuente Académica

**Fuente:** 
Sensitize and Qualify University Teachers for Digital Accessibility - DOI: https://doi.org/10.1007/978-3-031-61947-2_8

**Diseñado por:** 
Sheyla Barrazueta Mendoza

---

*Nota: El contenido textual de esta infografía se basa en el artículo citado, el cual está licenciado bajo Creative Commons Attribution 4.0 International (CC BY 4.0).*