# Notas

## Qué aprendí

- Un caso de prueba bueno se entiende solo: tiene contexto, entrada exacta y qué tiene que incluir la respuesta.
- Una rúbrica sirve si cada nivel dice qué se observa en la respuesta, no un adjetivo. Definir bien palabras como "renglón" evita discusiones al calificar.
- La frecuencia y la severidad de una falla son cosas distintas: una falla de privacidad en un solo caso pesa más que cuatro demoras menores.
- Una variante nueva no es mejor por defecto. Hay que correr los mismos casos y declarar las regresiones.
- Una mejora que aparece en un caso que el cambio no tocaba probablemente es variación entre ejecuciones, no efecto del cambio.

## Qué mejoraría

- Repetir cada caso 3 veces para medir la variación entre ejecuciones.
- Probar con un asistente conectado a un sistema de turnos real, para que las confirmaciones sean acciones verificadas.
- Que otra persona califique las respuestas, para reducir el sesgo de autor.
- Armar una Variante C para el caso de salud (TC-012), que falló en A y en B.
