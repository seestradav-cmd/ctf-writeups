# Hex - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 15/07/2026

## Descripción del reto
Flag codificada como string hexadecimal, hay que decodificarla a texto.

## Hipótesis inicial
Hexadecimal representa bytes en base 16. bytes.fromhex() convierte el string
hex a bytes reales, y luego .decode() lo pasa a texto legible.

## Proceso
Usé bytes.fromhex(hex_string) seguido de .decode() en el resultado.

## Solución
crypto{you_will_be_working_with_hex_strings_a_lot}

## Qué aprendí
- bytes.fromhex() es la función estándar para decodificar hex a bytes en Python
- Diferencia entre .encode() (str→bytes) y .decode() (bytes→str)
