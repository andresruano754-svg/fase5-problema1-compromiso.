# Fase 5 - Problema 1: Nivel de compromiso de sesiones

Curso: Fundamentos de Programación (213022) - UNAD
Estudiante: Mario Andrés Ruano Suárez - Grupo 213022A_2204

## Descripción
Programa en Python que clasifica el compromiso de sesiones de clientes
a partir de la duración (segundos) y el número de clics.

## Reglas
- Alto: duración > 180 s y clics > 8
- Bajo: duración < 60 s o clics < 3
- Medio: cualquier otro caso

## Estructura
- `problema1_compromiso.py`: matriz de sesiones, función `clasificar_compromiso` y procedimiento `mostrar_informe`.

## Ejecución
Requiere Python 3. Desde la carpeta del proyecto:

    python problema1_compromiso.py

## Salida esperada
Informe con el ID de cada cliente y su clasificación (Alto, Medio o Bajo).
