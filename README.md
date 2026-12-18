# Motor de Ajedrez en Go + UI Web (18 Dic 2026 – 25 Ene 2027)

Objetivo: Retomar la programación a mano (sin IA), dominar Go (`structs`, `interfaces`, punteros, `go test`, `net/http`), debugging y lógica limpia antes de iniciar en PolyWorks el 25 de enero.

## Reglas de trabajo
- [ ] Desactivar Copilot / autocompletado de IA en VS Code durante este proyecto.
- [ ] Consultar únicamente documentación oficial (`go.dev/doc`, `pkg.go.dev`), errores del compilador y el debugger de VS Code (Delve).
- [ ] Hacer al menos un commit al terminar cada sesión.
- [ ] Al terminar cada bloque, explicar en voz alta qué hace el código y por qué se diseñó así.

---

## Calendario General

| Fechas | Etapa | Enfoque |
| :--- | :--- | :--- |
| **18 – 20 Dic** | Fase 0 | Setup de Go, matrices `[8][8]`, imprimir tablero y mover en consola |
| **21 – 27 Dic** | Fase 1 | `structs` e `interfaces`: modelar las 6 piezas y sus movimientos *(24–25 Dic libres)* |
| **28 Dic – 3 Ene** | Fase 2 | Turnos, manejo de errores (`error`), debugger y `go test` *(31 Dic–1 Ene libres)* |
| **4 – 10 Ene** | Fase 3 | Reglas reales: Jaque, movimientos legales (`undo`), Jaque Mate y Enroque/Promoción |
| **11 – 17 Ene** | Fase 4 | Bot con Minimax + Alfa-Beta (que te gane) + API `net/http` + UI en Angular/TS |
| **18 – 22 Ene** | Fase 5 | Repaso rápido de Python (POO con clases), Code Review en voz alta y Git |
| **23 – 24 Ene** | Cierre | Descanso total antes de entrar |
| **25 Ene** | **Día 1** | **Inicio en PolyWorks** |

---

## Checklist Paso a Paso

### Fase 0: Setup y Tablero Base en Go (18 – 20 Dic)
- [ ] Crear repositorio en GitHub (ej. `go-chess-engine`) y clonarlo.
- [ ] Inicializar módulo de Go (`go mod init github.com/tu-usuario/go-chess-engine`).
- [ ] Apagar extensiones de IA en VS Code para este workspace (dejar solo la extensión oficial de Go).
- [ ] Crear `main.go` y comprobar `go run .` imprimiendo `"Hola Ajedrez"`.
- [ ] Crear archivo `board.go` (o paquete `chess/board.go`) con un `struct Tablero` que contenga una matriz fija `[8][8]string`.
- [ ] Escribir método `(t *Tablero) Imprimir()` que dibuje las 8 filas (8 al 1) y 8 columnas (`a` a `h`) en consola.
- [ ] Escribir función `ParsearCoordenada(pos string) (int, int, error)` que convierta `"e2"` a `(6, 4)` y devuelva `error` si es inválida (ej. `"z9"`).
- [ ] Colocar piezas iniciales como texto (`"T"`, `"C"`, `"A"`, `"D"`, `"R"`, `"P"` y minúsculas para negras).
- [ ] Escribir método `(t *Tablero) MoverSimple(origen, destino string) error` y probar mover piezas desde `main.go` leyendo de `os.Stdin`.

---

### Fase 1: `structs`, `interfaces` y Movimientos (21 – 27 Dic)
*(24 y 25 de diciembre libres)*
- [ ] Definir tipos base: `Color` (`Blanco`, `Negro`) y `Posicion { Fila, Col int }`.
- [ ] Definir una `interface Pieza` con métodos: `Color() Color`, `Simbolo() string`, y `MovimientosPosibles(pos Posicion, t *Tablero) []Posicion`.
- [ ] Cambiar la matriz del `Tablero` de `[8][8]string` a `[8][8]Pieza` (usando `nil` para casillas vacías).
- [ ] Actualizar `(t *Tablero) Imprimir()` para manejar `nil` sin causar *panic* (nil pointer dereference).
- [ ] Implementar `struct Torre` y su método `MovimientosPosibles` (4 direcciones rectas, respetar límites `0..7`, parar ante aliado y después de capturar enemigo).
- [ ] Implementar `struct Caballo` (8 saltos en "L").
- [ ] Implementar `struct Alfil` (4 diagonales).
- [ ] Implementar `struct Reina` (reutilizando lógica de líneas rectas + diagonales).
- [ ] Implementar `struct Rey` (8 casillas adyacentes).
- [ ] Implementar `struct Peon` (avance 1 o 2 casillas desde inicio si está libre, captura diagonal solo si hay enemigo).

---

### Fase 2: Motor de Turnos, Debugger y `go test` (28 Dic – 3 Ene)
*(31 de diciembre y 1 de enero libres)*
- [ ] Crear `struct Juego` con `Tablero` y `TurnoActual Color`.
- [ ] Implementar `(j *Juego) IntentarMover(origen, destino string) error` validando:
  - [ ] Coordenadas válidas.
  - [ ] Casilla origen no es `nil`.
  - [ ] La pieza pertenece al `TurnoActual`.
  - [ ] El destino está dentro de `MovimientosPosibles`.
  - [ ] Cambiar `TurnoActual` al terminar un movimiento válido.
- [ ] **Práctica de Debugger:** Instalar/verificar Delve (`dlv`), poner un breakpoint en VS Code dentro de `Torre.MovimientosPosibles`, correr en Debug y ver las variables paso a paso.
- [ ] Crear `board_test.go` y escribir tus primeros **8+ tests** con `testing.T`:
  - [ ] `TestParsearCoordenada` (válidas e inválidas).
  - [ ] `TestMovimientoTorre` (tablero libre, bloqueado por aliado, captura).
  - [ ] `TestMovimientoCaballo` (centro vs esquina).
  - [ ] `TestMovimientoPeon` (avance doble, bloqueo frontal, captura diagonal).
- [ ] Correr `go test ./...` y verificar todo en verde.

---

### Fase 3: Jaque, Jaque Mate y Reglas Especiales (4 – 10 Ene)
- [ ] Implementar `(t *Tablero) EncontrarRey(color Color) (Posicion, error)`.
- [ ] Implementar `(t *Tablero) EstaEnJaque(color Color) bool` (revisando si alguna pieza rival ataca la posición del rey).
- [ ] Implementar patrón `HacerMovimientoTemporal` y `DeshacerMovimiento` (guardando la pieza capturada para restaurarla) — clave para no clonar memoria a lo loco.
- [ ] Implementar `MovimientosLegales(pos Posicion) []Posicion` (simular cada movimiento, revisar si `EstaEnJaque` queda en `true`, deshacer, filtrar).
- [ ] Implementar detección de fin de partida:
  - [ ] Sin movimientos legales + en jaque $\rightarrow$ **Jaque Mate**.
  - [ ] Sin movimientos legales + sin jaque $\rightarrow$ **Ahogado (Tablas)**.
- [ ] Implementar **Promoción de Peón** (al llegar a fila 0 o 7).
- [ ] Implementar **Enroque** corto y largo (bandera `SeHaMovido` en `Rey` y `Torre`).
- [ ] Escribir tests en `go test` para Jaque, movimiento ilegal por autoponer al rey en jaque, y un Jaque Mate completo.

---

### Fase 4: El Bot (que te gane) + API HTTP + UI (11 – 17 Ene)
- [ ] **Bot v1:** Elige un movimiento legal al azar (`math/rand`).
- [ ] **Bot v2 (Evaluador):** Asigna puntaje a cada pieza (`P=100, C=320, A=330, T=500, D=900, R=20000`) + **Tablas de Posición** (bonus por controlar el centro).
- [ ] **Bot v3 (Minimax + Poda Alfa-Beta):** Buscar a **profundidad 3 o 4** y medir el tiempo con `time.Now()` (debe responder en menos de 1 segundo).
- [ ] Jugar una partida completa en terminal contra el Bot v3.
- [ ] **Backend HTTP en Go (`net/http`):**
  - [ ] `GET /api/board` $\rightarrow$ devuelve matriz actual, turno y estado (`en_curso`, `jaque_mate`, `tablas`).
  - [ ] `POST /api/move` $\rightarrow$ recibe origen/destino del jugador, valida, responde y ejecuta la jugada del Bot.
  - [ ] Configurar headers CORS básicos para conectar el frontend.
- [ ] **UI Web (Angular + TypeScript):**
  - [ ] Crear proyecto básico con Angular CLI (`ng new chess-ui`).
  - [ ] Crear un componente `TableroComponent` que pinte la cuadrícula 8x8 con CSS Grid y permita hacer clic en origen $\rightarrow$ destino.
  - [ ] Crear un servicio `ChessService` (`HttpClient`) que hable con tu servidor de Go.
  - [ ] ¡Jugar contra tu propio motor desde el navegador!

---

### Fase 5: Modo PolyWorks (18 – 22 Ene)
- [ ] **Repaso puente de Python (2–3 horas):** Escribir una clase simple en Python con herencia (`class Pieza` $\rightarrow$ `class Torre(Pieza)`) para que no llegues oxidado en POO clásica si te toca Python.
- [ ] **Simulacro de Code Review en voz alta:**
  - [ ] Explicar por qué usaste `interface Pieza` y `[8][8]Pieza` en Go.
  - [ ] Explicar cómo funciona `Hacer/Deshacer` en Minimax + Alfa-Beta.
  - [ ] Explicar cómo conectaste el frontend Angular con la API en Go.
- [ ] Limpieza de código (`gofmt`, nombres claros, eliminar código muerto) y `go test ./...` en verde.
- [ ] **23 y 24 de Enero:** Descansar totalmente antes del lunes 25.
