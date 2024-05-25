# Reporte de Accesibilidad en "Vinilos" Sprint 3 ‐ Iteración 3

## Análisis Basado en Test/Lab de firebase usando uno de los casos de prueba API 33

![alt text](image-10.png)

### Descripción General
Se exponen algunos problemas identificados y las posibles soluciones para mejorar la accesibilidad de la aplicación móvil "Vinilos".

### Tamaño de Objetivos Táctiles
**Problemas Identificados:**
1. **Elementos Táctiles Demasiado Pequeños:**
   - Se encontraron varios elementos táctiles con dimensiones inferiores a las recomendadas (48dp x 48dp).
   - Ejemplos:
     - Botón de comentario en la vista de detalles del álbum "Son del Caribe".
     - Campos de entrada de texto (Nombre, Teléfono, Email) en el formulario de creación de coleccionistas.
     - Elementos de la lista de coleccionistas (icono de menú de desbordamiento).

**Solución Propuesta:**
- Aumentar las dimensiones de los elementos táctiles a un mínimo de 48dp x 48dp para facilitar la interacción táctil y cumplir con las recomendaciones de accesibilidad.

### Contraste Bajo
**Problemas Identificados:**
1. **Relación de Contraste Insuficiente:**
   - Se identificaron varios elementos con una relación de contraste insuficiente entre el texto y el fondo.
   - Ejemplos:
     - Texto de los elementos en la lista de coleccionistas.
     - Información del álbum en la vista de detalles del álbum "Son del Caribe".

**Solución Propuesta:**
- Incrementar la relación de contraste entre el texto y el fondo para cumplir con los estándares de accesibilidad (WCAG 2.1 recomienda una relación de al menos 4.5:1 para texto normal).

### Etiquetas de Contenido
**Problemas Identificados:**
1. **Falta de Etiquetas Descriptivas:**
   - Algunos elementos interactivos carecen de descripciones adecuadas, lo que dificulta su uso con lectores de pantalla.
   - Ejemplos:
     - Campo de búsqueda en la lista de coleccionistas.
     - Botones y campos de entrada en el formulario de creación de coleccionistas.

**Solución Propuesta:**
- Añadir descripciones de contenido (`android:contentDescription`) a todos los elementos interactivos para mejorar la compatibilidad con lectores de pantalla y proporcionar una mejor experiencia a los usuarios con discapacidades visuales.

### Ejemplos Detallados
A continuación, se presentan ejemplos los problemas identificados:

1. **Elemento Táctil (Botón de Comentario):**
   - **Ruta de acceso:** `co.com.uniandes.vinilos:id/backImage`
   - **Problema:** Tamaño del elemento táctil es 24dp x 24dp.
   ![alt text](image-11.png)
   ![alt text](image-12.png)

2. **Contraste de la Imagen (Lista de Coleccionistas):**
   - **Ruta de acceso:** `co.com.uniandes.vinilos:id/action_bar/ActionMenuView[2]/OverflowMenuButton[1]`
   - **Problema:** Relación de contraste de 2.65.
   ![alt text](image-13.png)
   ![alt text](image-14.png)

3. **Etiqueta del Elemento (Campo de Búsqueda):**
   - **Ruta de acceso:** `co.com.uniandes.vinilos:id/search_src_text`
   - **Problema:** Falta de etiqueta descriptiva.
   ![alt text](image-15.png)
   ![alt text](image-16.png)
