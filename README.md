# ⚔️ Aventura RPG — Proyecto POO en Java

Juego de rol por turnos desarrollado en **Java (Swing)** que enfrenta a un héroe
(Guerrero o Arquero) contra oleadas de enemigos (Goblins, Esqueletos, Magos y
Jefes) a lo largo de 40 rondas. El proyecto aplica los pilares de la
Programación Orientada a Objetos —Herencia, Polimorfismo, Encapsulamiento,
Clases Abstractas y Composición— además de manejo de excepciones propias y
persistencia de datos por serialización.

---

## 📖 Descripción del proyecto

El jugador crea un héroe (**Guerrero** o **Arquero**), le pone un nombre y se
enfrenta en batallas por turnos contra enemigos generados aleatoriamente.
Cada combate resuelve automáticamente los turnos de ataque, aplica
habilidades especiales, efectos de estado (sangrado, congelado), críticos y
recompensas de experiencia. Al ganar suficiente experiencia el héroe sube de
nivel, lo que desbloquea nuevas habilidades pasivas propias de su clase.

A lo largo de la partida el héroe puede recoger y usar **ítems** (pociones,
armas, armaduras) desde un inventario limitado, y **guardar/cargar** su
progreso en cualquier momento gracias a la persistencia por serialización de
objetos.

### Mecánicas principales

**Clases jugables (Héroe)**

| Clase | Vida inicial | Daño base | Habilidades por nivel |
|---|---|---|---|
| **Guerrero** | 100 | 12 | Nv.5: golpe crítico (30% prob., x2 daño) · Nv.10: +20% vida y +10% daño (pasivo) · Nv.15: sangrado (25% prob.) |
| **Arquero** | 85 | 14 | Nv.5: sangrado (25% prob.) · Nv.10: flecha de hielo / congela (20% prob., doblada contra débiles al hielo) · Nv.15: disparo triple (15% prob., x3 daño) |

**Enemigos**

| Enemigo | Particularidad |
|---|---|
| **Goblin** | Débil a golpes críticos (recibe +50% de daño) |
| **Esqueleto** | Débil al hielo (más probabilidad de quedar congelado) |
| **Mago** | Sin debilidades, siempre recibe daño base |
| **Rey Goblin** (jefe) | Actúa dos veces en su primer turno; se enfurece (+20%–40% de daño) al bajar del 20% de vida |
| **Rey Mago** (jefe, ronda final) | 15% de probabilidad de curarse el 60% de su vida máxima cada turno |

Los jefes aparecen en rondas fijas de la aventura (Rey Goblin en las rondas
5, 15, 20 y 35; Rey Mago en las rondas 25, 30 y 40, siendo esta última el
enfrentamiento final).

**Efectos de estado**
- **Sangrado:** daño por turno equivalente a un 10% del daño base del héroe,
  acumulable hasta 3 veces (30%) mediante golpes críticos o disparos triples.
- **Congelado:** impide actuar al objetivo durante 1 turno.

**Inventario**
- Máximo de 5 ítems simultáneos.
- Catálogo de 10 ítems: pociones de curación, potenciadores de daño y de
  vida máxima.

**Persistencia**
- El progreso del héroe (nivel, vida, experiencia, inventario) se guarda en
  `guardado/heroe.dat` mediante serialización estándar de Java.

---

## 🕹️ Manual de instrucciones

### 1. Requisitos previos
- **JDK 8 o superior** instalado (con `javac` y `java` disponibles).
- Un IDE recomendado: **NetBeans** o **IntelliJ IDEA** (opcional, también se
  puede compilar por línea de comandos).

### 2. Cómo abrir y ejecutar el proyecto

**Opción A — NetBeans**
1. `Archivo → Nuevo Proyecto → Java with Existing Sources`.
2. Selecciona la carpeta `rpg-proyecto` y apunta la carpeta de fuentes a `src`.
3. Clic derecho sobre `com.rpg.Main` → *Run File* (prueba de lógica por consola).
4. Clic derecho sobre `com.rpg.gui.VentanaJuego` → *Run File* (interfaz gráfica).

**Opción B — IntelliJ IDEA**
1. `File → Open` → selecciona `rpg-proyecto`.
2. Marca la carpeta `src` como *Sources Root* (clic derecho → *Mark Directory as → Sources Root*).
3. Ejecuta `com.rpg.Main` o `com.rpg.gui.VentanaJuego` con el botón ▶ verde.

**Opción C — Línea de comandos**
```bash
cd rpg-proyecto
javac -d bin $(find src -name "*.java")
java -cp bin:src com.rpg.Main            # prueba de consola
java -cp bin:src com.rpg.gui.VentanaJuego   # interfaz gráfica (recomendado)
```
> En Windows reemplaza `:` por `;` en el classpath: `-cp bin;src`.
> El classpath incluye `src` porque ahí residen las imágenes, sonidos y
> la fuente `pixel.ttf` que la GUI carga en tiempo de ejecución.

### 3. Cómo jugar (interfaz gráfica)

1. **Pantalla de inicio:** escribe el nombre de tu héroe y selecciona su
   clase (**Guerrero** o **Arquero**) en el menú desplegable. Pulsa
   **"INICIAR AVENTURA"**.
2. **Pantalla de batalla:** verás las barras de vida del héroe y del
   enemigo, sus retratos y un registro de eventos (log) con lo que ocurre
   en cada turno.
   - **ATACAR:** ejecuta el turno del héroe (con posibilidad de crítico,
     sangrado, congelado o disparo triple según la clase y el nivel) y
     luego el turno del enemigo automáticamente.
   - **INVENTARIO:** abre la lista de ítems disponibles; selecciona uno y
     pulsa **USAR** para aplicar su efecto (curar, subir daño o subir vida
     máxima) o **CANCELAR** para cerrar sin usar nada.
   - **GUARDAR:** guarda el progreso actual del héroe en `guardado/heroe.dat`.
   - **CARGAR:** recupera la última partida guardada y continúa desde ahí.
3. **Fin de combate:** al derrotar a un enemigo el héroe gana experiencia
   (y puede subir de nivel automáticamente); al llegar a 0 de vida el héroe
   pierde y la partida vuelve al menú principal.
4. **Fin de la aventura:** si derrotas al Rey Mago en la ronda 40 se
   muestra un mensaje de victoria y la partida concluye con éxito.

### 4. Manejo de errores

El juego controla situaciones inválidas mediante excepciones propias, de
modo que nunca se cae inesperadamente:
- `InventarioLlenoException`: se lanza si intentas recoger un ítem con el
  inventario ya al máximo (5 ítems).
- `ItemInvalidoException`: se lanza si se intenta usar o eliminar un ítem
  con un índice que no existe.
- `NivelInsuficienteException`: reservada para bloquear el uso de
  habilidades que aún no fueron desbloqueadas por nivel.

---

## 🗂️ Estructura del proyecto

```
rpg-proyecto/
├── README.md
├── rpg-proyecto.iml            # configuración de módulo (IntelliJ)
├── guardado/
│   └── heroe.dat                # partida guardada (se genera/actualiza al jugar)
├── out/production/               # binarios compilados por el IDE (auto-generado)
└── src/
    ├── com/rpg/
    │   ├── Main.java             # prueba de consola: valida la lógica sin GUI
    │   │
    │   ├── model/                 # Jerarquía de personajes
    │   │   ├── Personaje.java     # clase abstracta base (vida, daño, nivel, efectos)
    │   │   ├── Heroe.java         # abstracta: experiencia, inventario, habilidad especial
    │   │   ├── Guerrero.java      # héroe: crítico, bono pasivo, sangrado
    │   │   ├── Arquero.java       # héroe: sangrado, flecha de hielo, disparo triple
    │   │   ├── Enemigo.java       # abstracta: recompensa de XP, debilidades
    │   │   ├── Goblin.java        # enemigo: débil a crítico
    │   │   ├── Esqueleto.java     # enemigo: débil al hielo
    │   │   ├── Mago.java          # enemigo: sin debilidades
    │   │   ├── ReyGoblin.java     # jefe: doble turno inicial, enfurece
    │   │   └── ReyMago.java       # jefe: probabilidad de autocuración
    │   │
    │   ├── combate/                # Motor de batalla
    │   │   ├── Batalla.java       # orquesta turnos, refuerzos, victoria/derrota
    │   │   ├── EfectoEstado.java  # sangrado y congelado (duración, stacks)
    │   │   └── TipoAtaque.java    # enum: FISICO, CRITICO, HIELO
    │   │
    │   ├── items/                  # Sistema de inventario e ítems
    │   │   ├── Item.java          # ítem genérico (curar / ataque / vida máxima)
    │   │   ├── Inventario.java    # composición: máx. 5 ítems
    │   │   ├── ItemCatalogo.java  # catálogo estático de 10 ítems
    │   │   └── TipoItem.java      # enum: CURAR, ATAQUE, VIDA_MAXIMA
    │   │
    │   ├── excepciones/             # Excepciones personalizadas
    │   │   ├── InventarioLlenoException.java
    │   │   ├── ItemInvalidoException.java
    │   │   └── NivelInsuficienteException.java
    │   │
    │   ├── persistencia/
    │   │   └── GestorArchivos.java # guarda/carga el héroe por serialización
    │   │
    │   ├── juego/
    │   │   └── Juego.java          # flujo general: genera enemigos según la ronda
    │   │
    │   └── gui/                     # Interfaz gráfica (Swing)
    │       ├── VentanaJuego.java   # ventana principal: menú, batalla, inventario
    │       └── ReproductorAudio.java # reproduce música y efectos de sonido .wav
    │
    └── (recursos multimedia junto al código, cargados por classpath)
        ├── *.png                   # retratos de héroes y enemigos
        ├── fondo_*.jpg             # fondos de batalla y menús
        ├── *.wav                   # música y efectos de sonido
        └── pixel.ttf                # tipografía retro usada en la GUI
```

### Paquetes y responsabilidades

| Paquete | Responsabilidad |
|---|---|
| `model` | Jerarquía de personajes (`Personaje` → `Heroe`/`Enemigo` → subclases concretas). Aquí vive la Herencia y el Polimorfismo del proyecto. |
| `combate` | Motor de batalla: resuelve turnos, efectos de estado, invocación de refuerzos y condición de victoria. |
| `items` | Ítems e inventario, con relación de Composición (`Inventario` ◆── `Item`). |
| `excepciones` | Excepciones propias para validar operaciones sobre inventario y niveles. |
| `persistencia` | Guardado y carga del progreso mediante serialización de objetos. |
| `juego` | Controla el flujo general de la partida y la generación progresiva de enemigos/jefes por ronda. |
| `gui` | Interfaz gráfica Swing y reproducción de audio. |

### Notas de diseño (POO aplicada)

- **Encapsulamiento:** todos los atributos de `Personaje` son privados; la
  vida nunca puede superar `vidaMax` ni bajar de 0 gracias a los setters
  controlados.
- **Herencia:** `Heroe` y `Enemigo` extienden `Personaje`; cada clase
  concreta (`Guerrero`, `Arquero`, `Goblin`, etc.) hereda su comportamiento
  base.
- **Polimorfismo:** el método `atacar()` y `habilidadEspecial()` se
  sobreescriben en cada subclase para producir un comportamiento distinto.
- **Clases abstractas:** `Personaje`, `Heroe` y `Enemigo` no se instancian
  directamente; obligan a sus subclases a definir su propio comportamiento.
- **Composición:** `Inventario` contiene `Item`; si el inventario deja de
  existir, sus ítems dejan de tener sentido como parte del sistema.
- **Principio Abierto/Cerrado:** agregar un ítem nuevo solo requiere sumar
  una instancia en `ItemCatalogo`, sin modificar la clase `Item`.

---

## ✅ Estado actual

- Jerarquía completa de personajes implementada y funcional.
- Las tres habilidades por nivel de Guerrero y Arquero funcionan según lo
  descrito arriba.
- Los 5 tipos de enemigos (incluyendo los 2 jefes) están implementados con
  sus particularidades.
- Inventario y catálogo de 10 ítems operativos.
- Persistencia de partida por serialización (`guardado/heroe.dat`).
- Excepciones propias integradas en el flujo del inventario.
- GUI completa de un solo panel (`VentanaJuego`) con selección de clase,
  batalla, inventario, guardado y carga, música y efectos de sonido.

## 🔜 Posibles mejoras futuras

1. Separar la GUI en ventanas independientes (`VentanaInicio`,
   `VentanaBatalla`, `VentanaInventario`) si se busca fidelidad total a un
   diagrama de diseño original con múltiples ventanas.
2. Agregar una pantalla de estadísticas o historial de partidas.
3. Añadir más tipos de enemigos, ítems o habilidades para futuras rondas.
4. Incluir pruebas unitarias sobre `Batalla` y `EfectoEstado`.
