# Reporte de Accesibilidad en "Vinilos" Sprint 3 ‐ Iteración 3


Durante el Sprint 3 de desarrollo de la aplicación móvil "Vinilos", hemos enfocado nuestros esfuerzos en mejorar la accesibilidad de la aplicación. Reconociendo la importancia de la accesibilidad para proporcionar una experiencia inclusiva, hemos implementado varias mejoras y realizamos pruebas exhaustivas para asegurar que la aplicación sea accesible para todos los usuarios, incluyendo aquellos con discapacidades.

## Pruebas de Accesibilidad Realizadas

### Herramientas Utilizadas

1. **TalkBack:** Utilizamos TalkBack, la herramienta nativa de Android, para evaluar cómo los usuarios con discapacidades visuales interactúan con la aplicación.
2. **Accessibility Scanner:** Instalamos y ejecutamos Accessibility Scanner para identificar oportunidades de mejora en la accesibilidad de la aplicación.
3. **Pruebas Automatizadas de Accesibilidad:** Implementamos pruebas automatizadas usando la librería Accessibility Testing Framework for Android para validar los cambios de accesibilidad de manera continua.

### Tipos de Pruebas Realizadas

1. **Pruebas de Lectores de Pantalla:**
   - **Descripción de Contenido:** Verificamos que todos los elementos de la interfaz de usuario tuvieran descripciones de contenido adecuadas utilizando el atributo `android:contentDescription`.
   - **Navegación Táctil:** Aseguramos que la navegación táctil fuera coherente y que todos los componentes interactivos fueran fácilmente localizables y usables mediante TalkBack.

2. **Pruebas de Texto a Voz y Voz a Texto:**
   - **Implementación de Text to Speech (TTS):** Probamos la funcionalidad TTS en varias secciones de la aplicación para garantizar que el contenido textual pudiera ser leído en voz alta correctamente.
   - **Reconocimiento de Voz:** Verificamos que los comandos de voz y la conversión de voz a texto funcionaran de manera eficiente, permitiendo a los usuarios interactuar con la aplicación sin necesidad de utilizar el teclado.

3. **Pruebas de Contraste de Colores:**
   - **Evaluación de Contraste:** Revisamos todos los elementos visuales para asegurarnos de que los colores cumplieran con los estándares de contraste recomendados para usuarios con daltonismo y otras deficiencias visuales.

4. **Pruebas de Tamaño de Interfaz:**
   - **Tamaño Mínimo de Componentes:** Verificamos que todos los componentes interactivos tuvieran un tamaño mínimo de 48 dp por 48 dp, según las recomendaciones para la exploración táctil.

## Mejoras Implementadas

### Descripciones de Contenido

- Añadimos descripciones de contenido detalladas (`android:contentDescription`) a todos los elementos de la interfaz de usuario, asegurando que TalkBack pudiera proporcionar información adecuada a los usuarios.

### Text to Speech (TTS)

- Implementamos TTS en las secciones críticas de la aplicación, permitiendo a los usuarios escuchar la información clave de manera clara y precisa.

### Reconocimiento de Voz

- Mejoramos la funcionalidad de reconocimiento de voz para permitir comandos de voz precisos y la conversión de voz a texto en áreas como la búsqueda y la navegación dentro de la aplicación.

### Contraste de Colores

- Ajustamos los colores de la interfaz para cumplir con los estándares de contraste, mejorando la legibilidad y la visibilidad para usuarios con deficiencias visuales.

### Tamaño de Componentes

- Aseguramos que todos los componentes interactivos tuvieran un tamaño adecuado para facilitar la navegación táctil, siguiendo la recomendación de un tamaño mínimo de 48 dp por 48 dp.

## Resultados de las Pruebas

Las pruebas de accesibilidad realizadas durante el Sprint 3 arrojaron los siguientes resultados:

- **TalkBack:** La navegación y la descripción del contenido mediante TalkBack fueron fluidas y precisas, mejorando significativamente la experiencia para usuarios con discapacidades visuales.
- **Accessibility Scanner:** Identificamos y corregimos varias oportunidades de mejora, como la falta de descripciones de contenido en algunos elementos y problemas menores de contraste de colores.
- **Pruebas Automatizadas:** Las pruebas automatizadas validaron consistentemente las mejoras de accesibilidad implementadas, asegurando que la aplicación cumpliera con los estándares de accesibilidad en cada iteración de desarrollo.
- **Firebase Test Lab:** Las pruebas en Firebase Test Lab aseguraron una cobertura amplia en diferentes dispositivos y escenarios, identificando y corrigiendo problemas específicos de accesibilidad en diversos contextos de uso.


## Conclusión

Durante el Sprint 3, logramos mejorar considerablemente la accesibilidad de la aplicación "Vinilos". Las mejoras implementadas y las pruebas exhaustivas nos permiten ofrecer una experiencia más inclusiva y accesible para todos los usuarios, independientemente de sus habilidades o limitaciones. Continuaremos evaluando y mejorando la accesibilidad en futuros sprints para asegurar que la aplicación cumpla con los más altos estándares de accesibilidad y usabilidad.