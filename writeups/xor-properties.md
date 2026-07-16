# XOR Properties - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 15/07/2026

## Descripción del reto
Se dan 4 líneas de datos: KEY1, KEY2^KEY1, KEY2^KEY3, y FLAG^KEY1^KEY3^KEY2.
Hay que usar las propiedades de XOR (conmutativa, asociativa, identidad, auto-inverso)
para despejar la flag.

## Hipótesis inicial
XOR es su propio inverso (A^A=0) y conmutativo/asociativo, así que se puede despejar
cada clave paso a paso como una ecuación algebraica, aplicando XOR con lo ya conocido
para "cancelar" términos.

## Proceso
1. KEY2 = (KEY2^KEY1) ^ KEY1
2. KEY3 = (KEY2^KEY3) ^ KEY2
3. FLAG = (FLAG^KEY1^KEY3^KEY2) ^ KEY1 ^ KEY3 ^ KEY2 (todas las claves se cancelan)

Implementado con bytes.fromhex() para convertir cada valor, y xor() de pwntools
anidado para aplicar la cadena completa de una vez.

## Solución
Ver exercisexor.py / script correspondiente en esta carpeta.

## Qué aprendí
- Las propiedades algebraicas de XOR permiten resolver cadenas de cifrado sin
  necesidad de fuerza bruta cuando se tienen suficientes ecuaciones relacionadas
- xor() de pwntools acepta anidamiento directo: xor(a, xor(b, c))
