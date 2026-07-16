# XOR Single Byte (Brute Force) - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 15/07/2026

## Descripción del reto
Datos cifrados con XOR usando un solo byte como clave, clave desconocida.

## Hipótesis inicial
Un solo byte tiene solo 256 valores posibles (0-255), así que fuerza bruta total
es viable y rápida computacionalmente.

## Proceso
Loop de 0 a 255, aplicando xor(datos, clave) en cada iteración e intentando
decodificar a texto (con try/except para saltar los que no son UTF-8 válido).
Inspección visual del output para encontrar la única línea con formato crypto{...}.

## Solución
Clave correcta: 16 (0x10). Flag: crypto{0x10_15_my_f4v0ur173_by7e}

## Qué aprendí
- Fuerza bruta de un solo byte es trivial (256 iteraciones)
- try/except es necesario para evitar que UnicodeDecodeError corte el loop
