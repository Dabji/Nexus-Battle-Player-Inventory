# 🎓 Aprende con Player-Inventory / Learn with Player-Inventory

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Player-Inventory** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo evitar que un objeto se duplique o se pierda cuando cinco servicios lo mueven?

## Paso 1: Elegir el tamaño del agregado

El inventario completo es un documento. MongoDB guarda un documento de forma atómica, así que no hace falta coordinar varias escrituras.

> **Aprendizaje clave:** diseña los datos según lo que debe cambiar junto.

## Paso 2: Hacer repetible cada entrega

La red falla y los servicios reintentan. Cada entrega guarda su identificador; si llega otra vez, se devuelve el resultado anterior.

> **Aprendizaje clave:** en un sistema distribuido, «exactamente una vez» se construye con identificadores.

## Paso 3: Comprometer antes de mover

Publicar una subasta no quita el objeto: lo compromete. Si nadie puja, se libera; si se vende, se consume.

> **Aprendizaje clave:** reservar primero permite arrepentirse sin perder nada.

## 🧪 Ejercicios

1. Calcula cuánta experiencia total necesita un héroe para llegar al nivel 8 y contrástalo con `ExperiencePolicy`.
2. Escribe una prueba que entregue dos veces la misma operación y compruebe que la cantidad no cambia.
3. Explica por qué ver el inventario ajeno responde 404 y no 403.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Player-Inventory** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you keep an item from being duplicated or lost when five services move it?

## Step 1: Choose the aggregate size

The whole inventory is one document. MongoDB writes a document atomically, so there is nothing to coordinate.

> **Key takeaway:** shape your data around what must change together.

## Step 2: Make every grant repeatable

Networks fail and services retry. Each grant stores its identifier; if it arrives again, the previous result is returned.

> **Key takeaway:** in a distributed system, "exactly once" is built with identifiers.

## Step 3: Commit before moving

Listing an auction does not remove the item: it commits it. With no bids it is released; when sold it is consumed.

> **Key takeaway:** reserving first lets you back out without losing anything.

## 🧪 Exercises

1. Work out the total experience a hero needs to reach level 8 and compare it with `ExperiencePolicy`.
2. Write a test that grants the same operation twice and checks that the amount does not change.
3. Explain why asking for someone else's inventory returns 404 instead of 403.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
