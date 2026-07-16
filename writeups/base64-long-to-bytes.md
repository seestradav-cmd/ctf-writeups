# Base64 / long_to_bytes - Cryptography

**Plataforma:** CryptoHack
**Dificultad:** Fácil
**Fecha:** 15/07/2026

## Descripción del reto
Un número entero grande representa la flag codificada, hay que convertirlo
a bytes y luego a texto legible.

## Hipótesis inicial
long_to_bytes() de pycryptodome (Crypto.Util.number) convierte directamente
un entero a su representación en bytes.

## Proceso
Usé long_to_bytes(x) del módulo Crypto.Util.number, seguido de .decode()
sobre el resultado (que ya es bytes, no requiere encode()).

## Solución
Ver exercisebase64.py / exerciselong.py en la carpeta cryptohack.

## Qué aprendí
- long_to_bytes() ya devuelve bytes, no hay que hacer encode() sobre el resultado
- Instalación de pycryptodome requiere el paquete "pycryptodome" pero se
  importa como "Crypto"
