---
name: coloring-book-generator
description: Skill extensible para generar ilustraciones y páginas de libros de colorear.
---

# Coloring Book Generator

## Estado
Esta skill está en fase inicial. Todavía no contiene una implementación de generación.

## Propósito
Definir el comportamiento de un agente especializado en la creación de ilustraciones para libros de colorear.

## Responsabilidades futuras

- Interpretar historias, escenas y personajes.
- Generar ilustraciones aptas para colorear.
- Mantener consistencia visual entre páginas.
- Adaptar las ilustraciones al formato del libro.
- Preparar imágenes para impresión.
- Validar que las ilustraciones cumplan los requisitos del proyecto.

## Estrategia de generación

La implementación deberá evaluar las capacidades disponibles:

1. Si el modelo actual permite generar imágenes, utilizar esa capacidad.
2. Si no dispone de generación de imágenes, evaluar una alternativa basada en SVG.
3. Mantener una interfaz de generación independiente del proveedor o modelo utilizado.

## Restricciones

- No asumir que el modelo actual tiene capacidades de generación de imágenes.
- No implementar proveedores específicos sin una decisión previa.
- No generar imágenes hasta que exista una solicitud concreta.
- Mantener esta skill extensible.

## Implementación

Pendiente.