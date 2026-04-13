# Historias de Usuario - Proyecto Sokoban

---

## 1. Registro y acceso

### HU1 — Crear perfil de jugador

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador nuevo |
| Quiero | crear un perfil con mis datos personales |
| Para | que el sistema identifique mis partidas y progreso |

| Escenario | Perfil creado correctamente |
|-----------|---------------------------|
| Given | el jugador se encuentra en la pantalla de registro |
| When | completa los campos de nombre, correo, username, avatar y nivel de experiencia con datos validos |
| Then | el sistema genera el perfil y redirige al menu principal |

| Escenario | Nombre de usuario no disponible |
|-----------|-------------------------------|
| Given | el username que ingreso ya esta registrado en el sistema |
| When | confirma el formulario |
| Then | el sistema bloquea el registro y muestra una alerta indicando que debe elegir otro username |

| Escenario | Formulario incompleto |
|-----------|----------------------|
| Given | el jugador dejo uno o mas campos obligatorios sin llenar |
| When | intenta confirmar el registro |
| Then | el sistema resalta los campos pendientes y no permite avanzar |

---

### HU2 — Navegar desde el menu principal

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador registrado |
| Quiero | ver el menu principal con todas las opciones del juego |
| Para | acceder a la funcionalidad que necesite |

| Escenario | Menu visible tras registro |
|-----------|--------------------------|
| Given | el jugador acaba de completar su registro |
| When | el sistema carga la siguiente pantalla |
| Then | se presenta el menu con las opciones: nueva partida, continuar, ranking, estadisticas, ayuda y salir |

| Escenario | Retorno al menu desde cualquier pantalla |
|-----------|----------------------------------------|
| Given | el jugador se encuentra en cualquier seccion del juego |
| When | selecciona la opcion de volver al menu |
| Then | el sistema lo lleva de regreso al menu principal |

---

## 2. Configuracion de partida

### HU3 — Elegir nivel de dificultad

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | seleccionar entre nivel basico, avanzado o experto |
| Para | jugar un escenario acorde a mi experiencia |

| Escenario | Inicio de nivel basico o avanzado |
|-----------|----------------------------------|
| Given | el jugador se encuentra en el selector de niveles |
| When | elige basico o avanzado |
| Then | el sistema carga el escenario correspondiente y comienza la partida con los contadores en cero |

| Escenario | Inicio de nivel experto |
|-----------|------------------------|
| Given | el jugador se encuentra en el selector de niveles |
| When | elige experto |
| Then | el sistema carga el escenario y muestra ademas la opcion de resolucion automatica |

| Escenario | Error al cargar escenario |
|-----------|--------------------------|
| Given | el archivo del nivel presenta un problema de formato |
| When | el sistema intenta procesarlo |
| Then | cancela la carga, muestra un aviso de error y regresa al selector de niveles |

---

## 3. Mecanica del juego

### HU4 — Desplazar al personaje

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | mover al personaje usando las flechas del teclado o WASD |
| Para | recorrer el almacen y resolver el nivel |

| Escenario | Desplazamiento a casilla libre |
|-----------|-------------------------------|
| Given | la casilla en la direccion elegida no tiene obstaculos |
| When | el jugador ingresa una direccion |
| Then | el personaje avanza una casilla y el contador de movimientos sube en uno |

| Escenario | Desplazamiento impedido por muro |
|-----------|---------------------------------|
| Given | la casilla destino contiene un muro |
| When | el jugador ingresa esa direccion |
| Then | el personaje se queda en su posicion sin alterar ningun contador |

---

### HU5 — Empujar cajas hacia los objetivos

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | empujar las cajas del almacen |
| Para | colocarlas sobre las posiciones objetivo y completar el nivel |

| Escenario | Caja empujada correctamente |
|-----------|----------------------------|
| Given | hay una caja junto al personaje y la casilla posterior a la caja esta libre |
| When | el jugador se desplaza hacia la caja |
| Then | la caja avanza una casilla en la misma direccion y el contador de empujes sube en uno |

| Escenario | Caja sin espacio para moverse |
|-----------|------------------------------|
| Given | la casilla posterior a la caja contiene un muro o una segunda caja |
| When | el jugador intenta avanzar hacia ella |
| Then | tanto la caja como el personaje permanecen en su lugar |

---

### HU6 — Detectar victoria automaticamente

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | que el juego reconozca cuando complete el nivel |
| Para | recibir confirmacion de que gane |

| Escenario | Todas las cajas en posicion |
|-----------|----------------------------|
| Given | el jugador acaba de mover la ultima caja a un objetivo |
| When | el sistema verifica el estado del tablero |
| Then | se detiene el cronometro, se bloquean los controles y se muestra la pantalla de victoria con el resumen de la partida |

| Escenario | Cajas pendientes por ubicar |
|-----------|----------------------------|
| Given | al menos una caja no esta sobre un objetivo |
| When | el sistema verifica el tablero tras cada movimiento |
| Then | la partida continua con normalidad |

---

## 4. Control de partida

### HU7 — Reiniciar el nivel en curso

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | reiniciar el nivel actual desde cero |
| Para | volver a intentarlo con una estrategia diferente |

| Escenario | Reinicio tras confirmacion |
|-----------|---------------------------|
| Given | el jugador tiene una partida activa con progreso |
| When | solicita reiniciar y confirma en el dialogo |
| Then | el tablero regresa a su disposicion original, los contadores y el cronometro vuelven a cero |

| Escenario | Reinicio cancelado |
|-----------|-------------------|
| Given | el jugador solicita reiniciar |
| When | decide cancelar en el dialogo de confirmacion |
| Then | la partida continua exactamente como estaba |

---

### HU8 — Pausar y reanudar la partida

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | pausar el juego temporalmente |
| Para | atender algo externo sin que el tiempo siga corriendo |

| Escenario | Juego en pausa |
|-----------|---------------|
| Given | la partida esta activa |
| When | el jugador activa la pausa |
| Then | el cronometro se congela, los controles de movimiento se desactivan y aparece el menu de pausa con opciones de reanudar, reiniciar o volver al menu |

| Escenario | Reanudacion del juego |
|-----------|----------------------|
| Given | el juego se encuentra pausado |
| When | el jugador selecciona reanudar |
| Then | el cronometro retoma la cuenta y los controles se reactivan |

---

### HU9 — Deshacer la ultima jugada

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | poder retroceder mi ultimo movimiento |
| Para | corregir un error sin necesidad de reiniciar todo el nivel |

| Escenario | Retroceso de un movimiento |
|-----------|---------------------------|
| Given | el jugador ha realizado al menos una jugada en el nivel |
| When | presiona el boton de deshacer |
| Then | el personaje y las cajas afectadas regresan a la posicion del turno anterior y los contadores se ajustan |

| Escenario | No hay jugadas para retroceder |
|-----------|-------------------------------|
| Given | el jugador esta en el estado inicial del nivel o ya deshizo todas las jugadas |
| When | intenta deshacer |
| Then | no ocurre ningun cambio en el tablero |

---

## 5. Persistencia

### HU10 — Guardar el progreso de la partida

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | que mi partida se almacene |
| Para | poder retomarla en otro momento sin perder lo avanzado |

| Escenario | Guardado al abandonar partida |
|-----------|------------------------------|
| Given | el jugador esta en una partida activa |
| When | decide salir al menu o cerrar la aplicacion |
| Then | el sistema almacena el estado completo de la partida y confirma el guardado |

| Escenario | Guardado por decision del jugador |
|-----------|----------------------------------|
| Given | el jugador quiere asegurar su progreso sin salir |
| When | selecciona la opcion de guardar |
| Then | el sistema almacena el estado y muestra un aviso de confirmacion |

---

### HU11 — Retomar una partida guardada

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | cargar una partida que guarde previamente |
| Para | continuarla desde el punto donde la deje |

| Escenario | Restauracion exitosa |
|-----------|---------------------|
| Given | el jugador tiene una partida almacenada |
| When | selecciona continuar partida en el menu |
| Then | el sistema reconstruye el tablero con las posiciones, contadores y tiempo guardados |

| Escenario | No hay partida almacenada |
|-----------|--------------------------|
| Given | no existe ninguna partida guardada para ese jugador |
| When | selecciona continuar partida |
| Then | el sistema muestra un aviso indicando que no hay progreso previo disponible |

---

## 6. Resultados y estadisticas

### HU12 — Consultar resultados al finalizar un nivel

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | ver un resumen de mi desempeno al ganar |
| Para | saber como me fue en ese intento |

| Escenario | Pantalla de resultados tras victoria |
|-----------|-------------------------------------|
| Given | el jugador acaba de completar un nivel |
| When | se muestra la pantalla de victoria |
| Then | aparecen los movimientos totales, empujes realizados y tiempo empleado en ese nivel |

| Escenario | Avanzar al siguiente nivel |
|-----------|---------------------------|
| Given | el jugador se encuentra en la pantalla de resultados |
| When | elige continuar jugando |
| Then | el sistema carga el siguiente nivel disponible |

---

### HU13 — Consultar estadisticas personales

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | acceder a un resumen de todas mis partidas |
| Para | analizar mi progreso general en cada nivel |

| Escenario | Estadisticas con datos |
|-----------|----------------------|
| Given | el jugador ha completado al menos un nivel |
| When | accede a la seccion de estadisticas desde el menu |
| Then | se muestra un resumen por nivel con movimientos, empujes y tiempos registrados |

| Escenario | Sin historial de partidas |
|-----------|--------------------------|
| Given | el jugador no ha completado ningun nivel |
| When | accede a estadisticas |
| Then | el sistema indica que aun no hay datos para mostrar |

---

### HU14 — Consultar ranking general

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | ver una tabla con los mejores resultados de todos los jugadores |
| Para | comparar mi desempeno con el de los demas |

| Escenario | Ranking con registros |
|-----------|----------------------|
| Given | existen resultados registrados para el nivel consultado |
| When | el jugador ingresa a la pantalla de ranking y selecciona un nivel |
| Then | el sistema muestra los mejores resultados ordenados por menor cantidad de movimientos, y en caso de empate, por menor tiempo |

| Escenario | Nivel sin registros en el ranking |
|-----------|----------------------------------|
| Given | no hay resultados para el nivel seleccionado |
| When | el jugador consulta el ranking |
| Then | el sistema muestra un mensaje indicando que no hay datos aun |

---

## 7. Indicadores en pantalla

### HU15 — Visualizar indicadores durante la partida

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | ver en pantalla mis movimientos, empujes, nivel actual y tiempo transcurrido |
| Para | monitorear mi desempeno mientras juego |

| Escenario | Indicadores siempre visibles |
|-----------|------------------------------|
| Given | el jugador se encuentra en una partida activa |
| When | observa la interfaz del juego |
| Then | se muestran de forma permanente el contador de movimientos, el contador de empujes, el nombre del nivel y el cronometro |

| Escenario | Contadores se actualizan al instante |
|-----------|-------------------------------------|
| Given | el jugador realiza un movimiento o empuje |
| When | la accion se refleja en el tablero |
| Then | el contador correspondiente se incrementa de inmediato |

---

## 8. Ayuda

### HU16 — Consultar el manual de usuario

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador nuevo |
| Quiero | leer las instrucciones del juego |
| Para | entender las reglas, los controles y el significado de los indicadores |

| Escenario | Apertura del manual |
|-----------|---------------------|
| Given | el jugador esta en el menu principal |
| When | selecciona ayuda |
| Then | se despliegan las pantallas del manual con descripcion del juego, reglas, controles y explicacion de indicadores |

| Escenario | Volver al menu desde el manual |
|-----------|-------------------------------|
| Given | el jugador esta consultando el manual |
| When | selecciona la opcion de regresar |
| Then | el sistema lo lleva al menu principal |

---

## 9. Nivel experto automatico

### HU17 — Observar resolucion automatica del nivel experto

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | ver como el sistema resuelve el nivel experto de forma animada |
| Para | observar una estrategia de solucion completa |

| Escenario | Resolucion automatica completada |
|-----------|----------------------------------|
| Given | el jugador se encuentra en el nivel experto |
| When | elige un metodo de resolucion del selector y presiona el boton de resolver |
| Then | el sistema calcula la solucion y la reproduce con una animacion paso a paso sobre el tablero |

| Escenario | Elegir metodo de resolucion |
|-----------|----------------------------|
| Given | el jugador esta en el nivel experto |
| When | despliega el selector de metodos |
| Then | puede escoger entre las distintas estrategias de resolucion disponibles |

| Escenario | Nivel sin solucion encontrada |
|-----------|------------------------------|
| Given | el jugador solicita la resolucion automatica |
| When | el sistema no logra hallar una secuencia valida |
| Then | se muestra un mensaje indicando que no fue posible encontrar una solucion |

---

## 10. Cierre del juego

### HU18 — Cerrar la aplicacion

| Campo | Descripcion |
|-------|-------------|
| Como | Jugador |
| Quiero | salir del juego de forma segura |
| Para | terminar mi sesion sin perder informacion |

| Escenario | Cierre desde el menu principal |
|-----------|-------------------------------|
| Given | el jugador esta en el menu sin partida activa |
| When | selecciona salir |
| Then | la aplicacion se cierra |

| Escenario | Cierre con partida en curso |
|-----------|----------------------------|
| Given | el jugador tiene una partida activa |
| When | selecciona salir |
| Then | el sistema le pregunta si desea guardar antes de cerrar |

| Escenario | Cierre desde el menu de pausa |
|-----------|------------------------------|
| Given | el juego esta pausado |
| When | el jugador elige salir |
| Then | el sistema ofrece guardar el progreso y luego ejecuta la accion seleccionada |
