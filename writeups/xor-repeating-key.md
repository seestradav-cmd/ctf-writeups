# XOR Repeating Key - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 15/07/2026

## Descripción del reto
Flag cifrada con una clave "secreta" desconocida, con la pista de recordar
el formato de flag (crypto{...}).

## Hipótesis inicial
Si se conoce el texto plano al inicio (crypto{), y XOR es reversible,
se puede calcular la clave directamente: texto_plano ^ texto_cifrado = clave.
Sin necesidad de fuerza bruta.

## Proceso
1. Tomé los primeros 7 bytes del cifrado (largo de "crypto{")
2. Hice xor(cifrado[:7], b"crypto{") para obtener fragmento de la clave
3. Resultado reveló "myXORke" — dedujo que la clave completa era "myXORkey" (8 chars)
4. Apliqué xor(cifrado_completo, b"myXORkey") — pwntools repite la clave
   cíclicamente si es más corta que los datos

## Solución
Clave: myXORkey. Flag obtenida al decodificar el resultado completo.

## Qué aprendí
- Conocer parte del texto plano permite "known-plaintext attack" para
  recuperar la clave sin fuerza bruta
- xor() de pwntools repite la clave automáticamente si es más corta que los datos
