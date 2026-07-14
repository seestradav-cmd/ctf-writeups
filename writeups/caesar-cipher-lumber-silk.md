# Caesar Cipher - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 14/07/2026

## Descripción del reto
Texto cifrado: "UDVKNA BRUT AJF NLQX", pista: "cifrado del emperador romano"

## Hipótesis inicial
La pista apunta directamente al Cifrado César, usado históricamente por Julio César.
Como no se especifica el desplazamiento, hay que probar los 25 posibles (fuerza bruta).

## Proceso
Usé CyberChef con la operación "ROT13 Brute Force", que prueba todos los
desplazamientos del alfabeto simultáneamente. Pegué el texto cifrado y
revisé las 25 salidas buscando la única que formara palabras en inglés legibles.

## Solución
Con Amount = 17, el texto descifrado es: "LUMBER SILK RAW ECHO"

## Qué aprendí
- CyberChef "ROT13 Brute Force" sirve para cualquier desplazamiento César, no solo 13
- La identificación visual de texto legible entre ruido es más rápida que analizar
  frecuencias cuando el mensaje es corto
