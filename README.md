# Actividad: Automatización con Selenium y JUnit 5

## Respuestas a las Cuestiones

1. **¿Qué hace la anotación @BeforeEach?**
Indica que el método debe ejecutarse antes de cada test. Se usa para configurar el driver y abrir la web.

2. **¿Para qué sirve assertTrue?**
Es una validación. Verifica que una condición sea verdadera; si es falsa, el test falla.

3. **¿Qué diferencia hay entre findElement() y findElements()?**
`findElement` busca un solo elemento (da error si no existe). `findElements` devuelve una lista con todos los que encuentre (no da error si está vacía).

4. **¿Por qué utilizamos una clase LoginPage?**
Para aplicar el patrón Page Object Model (POM), lo que hace que el código sea más ordenado, profesional y fácil de mantener si la web cambia.

## Verificación

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4125f9f6-b857-4ca8-9698-d018e591ba49" />
