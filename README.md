# 🪨📄✂️ Piedra, Papel o Tijera

Juego clásico de **piedra, papel o tijera** en Python, para jugar en la consola contra la computadora.

---

## 👤 Integrante

| Nombre | Rol |
|--------|-----|
| *Danilo Chaguancallo* | Desarrollo, diagramas y documentación |

## 📅 Fecha

13 de diciembre de 2026

---

## 🎯 Objetivo del sistema

Desarrollar un programa en Python que permita a un usuario jugar **piedra, papel o tijera** contra la computadora desde la terminal. Con este proyecto se practican conceptos básicos de programación:

- Entrada y salida de datos (`input()` / `print()`)
- Estructuras condicionales (`if` / `else`)
- Bucles (`while True` con `break`)
- Uso de módulos de la biblioteca estándar (`random`)
- Validación de datos ingresados por el usuario

---

## ⚙️ Descripción de funcionalidades

| # | Funcionalidad | Descripción |
|---|---------------|-------------|
| 1 | **Menú interactivo** | Muestra las opciones: `1. Piedra`, `2. Papel`, `3. Tijera` y `4. Salir del juego`. |
| 2 | **Elección del usuario** | El usuario escribe un número del 1 al 3 para elegir su jugada. |
| 3 | **Validación de la opción** | Si el usuario escribe una opción que no existe, aparece *"Opción no válida"* y el menú se muestra de nuevo. |
| 4 | **Jugada de la computadora** | La computadora elige al azar entre piedra, papel y tijera con `random.choice()`. |
| 5 | **Mostrar elecciones** | Se muestran la jugada del usuario y la de la computadora. |
| 6 | **Determinar el resultado** | Se aplican las reglas y se indica si el usuario **ganó**, **perdió** o hubo **empate**, con la razón (por ejemplo: *"La piedra rompe la tijera"*). |
| 7 | **Juego continuo** | Al terminar cada ronda, el menú vuelve a aparecer para seguir jugando. |
| 8 | **Salir del juego** | Con la opción `4`, el programa muestra un mensaje de despedida y termina. |

### Reglas

| Jugada | Le gana a | Pierde contra |
|--------|-----------|---------------|
| 🪨 Piedra | Tijera | Papel |
| 📄 Papel | Piedra | Tijera |
| ✂️ Tijera | Papel | Piedra |

---

## 📊 Diagramas

Los diagramas están en la carpeta [`diagramas/`](diagramas/). GitHub los muestra automáticamente porque están hechos con Mermaid.

- 🔄 [Diagrama de funcionalidad](diagramas/diagrama_funcionalidad.md): casos de uso y diagrama de flujo del juego.
- 🏗️ [Diagrama de arquitectura](diagramas/diagrama_arquitectura.md): componentes y capas del sistema.

### Vista rápida del flujo

```mermaid
flowchart TD
    A([Inicio]) --> B[Mostrar menú]
    B --> C[/Leer opción/]
    C --> D{¿Opción 4?}
    D -- Sí --> Z([Fin])
    D -- No --> E{¿Opción válida?}
    E -- No --> B
    E -- Sí --> F[Computadora elige al azar]
    F --> G[Comparar jugadas]
    G --> H[Mostrar resultado]
    H --> B
```

---

## 📁 Estructura del repositorio

```
piedra-papel-tijera/
├── piedra_papel_tijera.py        # Código completo del juego
├── README.md                     # Documentación del proyecto
├── .gitignore
└── diagramas/
    ├── diagrama_funcionalidad.md # Casos de uso y flujo
    └── diagrama_arquitectura.md  # Arquitectura del sistema
```

---

## ▶️ Cómo ejecutar

**Requisito:** tener instalado [Python 3](https://www.python.org/downloads/).

```bash
git clone https://github.com/<tu-usuario>/piedra-papel-tijera.git
cd piedra-papel-tijera
python piedra_papel_tijera.py
```

### Ejemplo de uso

```
=== PIEDRA, PAPEL O TIJERA ===
1. Piedra
2. Papel
3. Tijera
4. Salir del juego
Elige una opción (1, 2, 3 o 4): 1
Tu elección: piedra
Elección de la computadora: tijera
¡Ganaste! La piedra rompe la tijera.
1. Piedra
2. Papel
3. Tijera
4. Salir del juego
Elige una opción (1, 2, 3 o 4): 4
¡Gracias por jugar, ten una buena tarde!
```

---

## 🛠️ Tecnologías

- **Python 3**
- Módulo `random` de la biblioteca estándar
- **Mermaid** para los diagramas
