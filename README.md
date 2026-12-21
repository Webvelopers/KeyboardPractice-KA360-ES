# KeyboardPractice — Kinesis Advantage 360 — Español

**Versión:** 0.0.x-dev
**Teclado:** Kinesis Advantage 360
**Idioma de la interfaz:** Español
**Arquitectura:** Framework-free, offline-first, single-user

Aplicación web **offline-first** para aprender mecanografía táctil en un teclado **Kinesis Advantage 360** configurado para **Español (Latinoamérica)**. Sin registro, sin backend dinámico, sin base de datos externa, sin dependencias CDN — todo el contenido y la lógica se ejecutan localmente en el navegador. El servidor Node.js solo sirve archivos estáticos.

---

## Requisitos del sistema

- Un navegador moderno (Chrome, Firefox, Edge) con soporte para:
  - `LocalStorage`
  - `Service Worker` y `Cache API`
  - `Web Crypto API` (`window.crypto.subtle`)
  - `ES Modules`
  - `matchMedia` y `prefers-color-scheme`
- No se requiere conexión a Internet después de la primera carga.

---

## Cómo usar la aplicación

### 1. Servir los archivos

Esta carpeta contiene la versión compilada lista para producción. Debes servirla con un servidor HTTP estático. En este repositorio se usa GitHub Pages.

Luego abre [https://webvelopers.github.io/KeyboardPractice-KA360-ES/](https://webvelopers.github.io/KeyboardPractice-KA360-ES/) en tu navegador.

> También puedes usar cualquier otro servidor estático (Python `http.server`, `nginx`, etc.) apuntando a esta carpeta.

### 2. Primera carga

En la primera visita, el Service Worker se instala automáticamente y almacena en caché todos los archivos. A partir de ese momento, la aplicación funciona **completamente sin conexión**.

### 3. Pantalla de carga

Al iniciar, un cargador accesible muestra el progreso de inicialización con mensajes escalonados, una barra de progreso ARIA y un mínimo de 3 segundos de visibilidad. Una vez lista, se muestra la interfaz principal.

### 4. Flujo de inicio de sesión local

En el primer uso, la aplicación te guía para crear una **frase de contraseña local** que protegerá tus datos almacenados. En usos subsecuentes, debes ingresar tu frase de contraseña para desbloquear el almacenamiento cifrado. Este proceso es completamente local — nunca se envía información a ningún servidor.

> **Nota importante:** No existe una función "olvidé mi contraseña". La frase de contraseña es irrecuperable. Si la pierdes, deberás borrar todos los datos locales y empezar de nuevo.

---

## Arquitectura

La aplicación sigue una arquitectura modular basada en los principios de **Responsabilidad Única (SRP)** sin ningún framework de frontend:

| Capa | Función |
| ---- | ------- |
| **App** | Orquestación de bootstrap, inicialización, barra lateral, eventos del ciclo de vida |
| **Core** | Clase base Component, EventBus, contenedor DI, almacén de estado, tipos JSDoc |
| **Domain** | Lógica de negocio: curso adaptativo, sesión de práctica, métricas, progresión, definición de teclado |
| **Features** | Vistas de práctica, configuración, estadísticas, respaldo, seguridad, PWA, sonido |
| **Infrastructure** | Adaptadores de almacenamiento, cifrado, registro de auditoría, temas, sonido, depuración |
| **Shared** | Utilerías DOM seguras, renderizadores de UI reutilizables (teclas, diálogos, notificaciones) |

No se utiliza React, Vue, Angular, Svelte ni ninguna dependencia CDN. Todo es JavaScript Vanilla con módulos ES nativos.

---

## Funcionalidades principales

### Sistema de curso adaptativo

El curso se genera dinámicamente desde la disposición de teclado activa. No es un curso fijo de 50 lecciones — se adapta a tu nivel real:

1. **Diagnóstico inicial:** Escribes texto en prosa española para que el sistema evalúe tu velocidad y precisión actuales.
2. **Clasificación por niveles:** Tu desempeño se clasifica en uno de seis niveles mediante la fórmula `Índice = PPM × (Precisión / 100)` con compuertas de precisión mínima que evitan que la velocidad por sí sola infla la clasificación:

   | Nivel | PPM mínimo | Precisión mínima |
   | ----- | ---------- | ---------------- |
   | Inicial | — | 90 % |
   | Básico | 20 | 95 % |
   | Intermedio | 35 | 97 % |
   | Avanzado | 50 | 98 % |
   | Experto | 70 | 99 % |
   | Élite | 100 | 99 % |

3. **Ruta de aprendizaje personalizada:**
   - **Inicial:** Curso físico de pares de dedos en el KA360, introduciendo filas y columnas de forma incremental.
   - **Básico a Élite:** 30 lecciones por nivel. Cada una practica lo que dice su título (tildes, guiones, la letra ñ, b y v, verbos…) y la meta de velocidad sube poco a poco desde la que tienes hasta la que completa el nivel: 40 PPM en Básico, 60 en Intermedio, 80 en Avanzado y 100 en Experto.

### Curso guiado con palabras reales (`Práctica`)

La sección **Práctica** enseña las teclas escribiendo palabras reales en español y se detiene a trabajar las letras que fallas:

1. **Prueba inicial (opcional):** califica cada letra y marca los pasos que ya dominas. Termina antes si detecta muchos errores (8 letras falladas entre las últimas 30, o 15 pulsaciones equivocadas en la misma letra). `Empezar desde cero` la omite y `Repetir prueba`, dentro de `Todos los pasos`, la ofrece de nuevo.
2. **23 pasos:** cada uno agrega de una a tres letras, desde la fila base hasta las filas superior e inferior, acentos, mayúsculas y signos. Solo usa palabras con letras ya enseñadas, y frases reales en los pasos de los signos. Si tu distribución escribe `¿ ? ¡ !`, hay dos pasos más; asigna sus teclas en Configuración > Teclado.
3. **Pausa con refuerzo:** si una letra falla tres veces, la práctica se detiene al terminar la línea y genera una lección corta para esa letra. También la genera al final de la práctica si alguna letra quedó débil.
4. **Repetición:** después del refuerzo vuelve el mismo paso con palabras nuevas. El paso siguiente se abre cuando ya no hay letras débiles y la precisión es de al menos 92 %, sin velocidad mínima.
5. **Práctica continua:** el último paso usa frases reales. Eliges 1, 3 o 5 minutos; al cumplirse el tiempo, termina con la línea que estás escribiendo.

`Más prácticas` reúne lo que está fuera del curso:

- **Números y símbolos:** nueve temas con uso real (cifras, fechas, horas, precios, paréntesis, correos y otros signos). Cada intento trae un texto nuevo, con lo que tu teclado puede escribir.
- **Escribir mi texto:** te deja pegar un texto propio de hasta 2000 caracteres y practicar con él, sin nota mínima. El texto no se guarda: solo quedan tus resultados.

Cada paso trae además más palabras con las letras que más fallas y que ya puede escribir, las mismas de **Teclas por reforzar**: tres de cada diez palabras, cuatro si la letra baja del 90 % de precisión y cinco si baja del 85 %. Las letras del paso conservan al menos la mitad, y al empezar se indica, por ejemplo, `Con más D y R, las teclas que más fallas.`

El progreso de `Práctica` es independiente del curso adaptativo de `Aprendizaje`.

### Calentamiento del día

Antes de la primera práctica del día, `Aprendizaje` y `Práctica` te ofrecen **Calentar 1 minuto** con un máximo de cuatro teclas: primero las que más fallas, después las que han empeorado y las que llevas más tiempo sin usar, también números y signos. Es opcional, no tiene nota y no cambia tu curso.

### Práctica de mecanografía

- **Texto objetivo** con resaltado caracter por caracter en tiempo real: color verde para aciertos, rojo para errores.
- **Métricas en vivo:** PPM (palabras por minuto), precisión (%), errores y avance de la línea. El tiempo, la mejor racha y la diferencia con tu intento anterior aparecen en el resultado.
- **Finalización correcta:** El intento termina cuando se cubre la longitud completa del texto objetivo, incluso si hay errores registrados.
- **5 repeticiones** del texto objetivo por lección para reforzar la memoria muscular.
- **Selector de lección activa** bloqueado solo mientras hay una sesión en curso.

### Evaluación automática

En `Aprendizaje`, al finalizar cada intento, se evalúan todos estos criterios. La lección se aprueba **solo si se cumplen todos**:

| Criterio | Valor típico |
| -------- | ------------ |
| Precisión mínima | 95 % |
| Errores máximos | 5 % del texto |
| PPM mínimo | Según la lección (0 a 120) |
| Tiempo máximo | Calculado según la longitud del texto y el PPM objetivo |
| Texto completado | Toda la longitud del texto objetivo cubierta |

- Las lecciones con PPM objetivo ≥ 100 requieren **2 intentos exitosos** para ser dominadas.
- Las lecciones fallidas **no degradan** una lección ya dominada.
- Los ejercicios con errores se agregan a una **cola de repaso** (hasta 60 ítems) para reforzar el aprendizaje.
- Las lecciones dominadas vuelven a repasarse después de **1, 3, 7, 14 y 30 días**. Si fallas un repaso, se empieza otra vez desde un día.

### Teclado visual KA360

Durante la práctica, se muestra un teclado Kinesis Advantage 360 interactivo que resalta la siguiente tecla esperada. Sirve como guía visual opcional para reducir la carga cognitiva mientras se desarrolla la memoria muscular.

- Se puede mantener visible incluso en modo concentración.
- Las teclas con acentos y caracteres muertos se resuelven mediante alias para facilitar la escritura en español.

### Modo concentración

Al iniciar una práctica, los elementos secundarios (encabezado, barra lateral, teclado visual y panel de curso) se ocultan automáticamente para reducir distracciones. Al finalizar el intento, todo se restaura. Puedes mantener el teclado visual visible si lo prefieres.

### Resultado del intento

Cada intento termina en un solo mensaje, igual en `Aprendizaje` y en `Práctica`:

- **Resultado:** qué pasó y, en las lecciones, de 0 a 3 estrellas.
- **Cifras:** PPM, precisión, tiempo y mejor racha.
- **Tecla más fallada:** cuál fue y qué tecla escribiste en su lugar.
- **Qué sigue:** el botón lo dice (`Siguiente lección`, `Empezar refuerzo`, `Volver a la lección`).
- **Confusiones:** cada tecla recuerda las dos teclas que más pulsas en su lugar. Los refuerzos, **Practicar estas teclas** y el calentamiento practican el par (`tr rtr rt trt`) también otro día, y cuando la tecla te sale bien la confusión se olvida.
- **Reforzar:** si no superas una lección de `Aprendizaje`, o la app la pausa, y alguna letra falló claramente, aparece también `Reforzar D y R`. Abre en `Práctica` una lección corta para esas letras, sin nota, que termina con `Volver a la lección`. Es opcional: la lección y tu progreso no cambian. Con Tab pasas de un botón al otro.

### Pausa inteligente (Smart Stop)

En `Aprendizaje`, si se supera el umbral de errores o el tiempo máximo antes de completar el texto, la práctica se detiene automáticamente para evitar el sobreentrenamiento incorrecto. El mensaje indica la tecla que más fallaste.

### Sonidos mecánicos Cherry MX

La aplicación sintetiza sonidos de teclado mecánico mediante la Web Audio API — sin archivos de audio externos. Hay señales distintas para la tecla correcta, la incorrecta y las líneas sin errores.

En Configuración > Práctica puedes activarlos, ajustar el volumen y probar cada señal. Cada sonido se compone de tres capas sintetizadas: clic (onda triangular), impacto (onda senoidal) y textura (ruido de banda).

### Retroalimentación constructiva

La aplicación usa mensajes breves y no punitivos para guiar tu práctica:

- *"Coloca tus manos, respira y empieza cuando estés listo."*
- *"Buen control. Repite una vez más para consolidar."*
- *"Disminuye la velocidad y mantén la precisión."*
- *"Excelente precisión. Ahora aumenta el ritmo gradualmente."*

---

## Navegación y paneles

La interfaz se organiza en cuatro secciones principales, accesibles desde la barra lateral o, en pantallas de menos de 1024 px, desde la barra inferior. Ahí está también el botón con tu nombre (`Perfil` y `Cerrar sesión`):

| Sección | Descripción |
| ------- | ----------- |
| **Aprendizaje** | Curso adaptativo con lecciones y evaluaciones. Muestra qué vas a escribir, las teclas de la lección, la meta y tu último intento. `Todas las lecciones` abre la lista completa. |
| **Práctica** | Curso guiado con palabras reales que refuerza las letras con errores. En **Más prácticas** tienes números y símbolos, y puedes usar un texto propio. |
| **Progreso** | Tres pestañas: **Resumen** (qué continuar, minutos por día, meta de hoy, tendencia de precisión y PPM de 14 días, 3 meses o 1 año, teclas que fallas o en las que tardas más y últimas sesiones; una tecla cuenta como débil con al menos 20 pulsaciones y menos del 93 % de precisión reciente; debajo verás cuánto mejoró cada una desde que entró, por ejemplo `Desde que entraron: W 78% → 85% en 9 días.`, y las que dejaron de fallar en los últimos 14 días, `Ya no fallan: R 81% → 97% en 12 días.`), **Teclas** (dominio de cada tecla y resumen por dedo y mano; toca una tecla para ver sus datos y, si la confundes a menudo, `Se confunde con: T`) y **Recorrido** (niveles terminados y todas las lecciones de `Aprendizaje` o `Práctica`, por etapas). |
| **Configuración** | Cinco grupos: **General** (instalar la app, versión y actualizaciones), **Práctica** (meta diaria, ayuda visual, líneas visibles y sonido), **Apariencia** (tema y tamaño del texto), **Teclado** (distribuciones, asignación de las teclas que faltan y edición de teclas) y **Privacidad y datos** (bloqueo, frase, respaldo, almacenamiento permanente, registro de actividad y borrado). |

---

## Almacenamiento y seguridad

### Cifrado en reposo

Todos los datos de la aplicación se almacenan cifrados en `LocalStorage` usando el estándar **Web Crypto API**:

- **Cifrado:** AES-GCM (Autenticado)
- **Derivación de clave:** PBKDF2 con SHA-256
- **Sal aleatoria:** Por cada almacén, única e independiente
- **IV fresco:** Por cada escritura cifrada
- **Frase de contraseña:** Solo existe en memoria durante la sesión desbloqueada — nunca se persiste

### Respaldo cifrado

Puedes exportar e importar respaldos completos o parciales desde Configuración > Privacidad y datos:

- **Cifrado AES-GCM** con firma de integridad SHA-256.
- **Importación atómica:** Si algo falla durante la importación, tus datos actuales se conservan intactos.
- **Cobertura selectiva:** Puedes elegir qué categorías incluir: progreso, evaluaciones adaptativas, estadísticas, historial, preferencias, disposiciones de teclado y registro de actividad.
- **Aviso de respaldo:** `Privacidad y datos` muestra la fecha del último respaldo completo, y `Progreso` te avisa cuando llevas mucha práctica sin respaldar.
- **Almacenamiento permanente:** Puedes pedir al navegador que no borre tus datos cuando falte espacio. No sustituye al respaldo.

### Política de frases de contraseña

Para crear nuevo almacenamiento protegido, la frase debe cumplir:

- Mínimo 12 caracteres
- Al menos una mayúscula
- Al menos una minúscula
- Al menos un número
- Al menos un símbolo especial
- Sin espacios en blanco

> **Nota importante:** Las frases creadas con versiones anteriores (políticas más permisivas) siguen siendo aceptadas para desbloquear.

### Privacidad

Todos los datos permanecen exclusivamente en tu navegador. No se envían a ningún servidor externo, no hay telemetría, no hay análisis de uso, no hay cuentas de usuario.

### Seguridad de contenido (CSP)

La aplicación aplica una política de seguridad de contenido estricta en producción que solo permite recursos del mismo origen:

- `connect-src 'self'` — Solo conexiones al mismo origen
- `worker-src 'self'` — Solo Service Workers del mismo origen
- `manifest-src 'self'` — Solo manifiestos del mismo origen

No se cargan recursos externos, scripts de terceros, fuentes CDN ni servicios de análisis.

---

## Panel de Configuración detallado

### General

- **Instalar la app:** muestra la versión actual y abre la instalación del navegador; si el navegador no la ofrece, explica los pasos
- **Buscar actualizaciones:** comprueba si hay una versión nueva y permite aplicarla con **Actualizar ahora**

### Práctica

- **Meta diaria:** de 5 a 60 minutos; lo que llevas hoy se ve en **Progreso**
- **Ayuda visual:** muestra el teclado con la siguiente tecla mientras escribes
- **Líneas visibles:** de 1 a 5, incluida la que escribes
- **Sonido:** activación, volumen y prueba de cada señal

### Apariencia

Tres opciones de tema visual:

| Tema | Descripción |
| ---- | ----------- |
| **Claro** | Fondo blanco, texto oscuro |
| **Oscuro** | Fondo oscuro (`#1a1a2e`), texto claro |
| **Sistema** | Sigue la preferencia del sistema operativo (`prefers-color-scheme`) |

El tema se aplica antes de que la aplicación se renderice (mediante `theme-preboot.js`) para evitar el flash de contenido sin estilo. Al menos 4.8:1 de contraste en texto verde sobre fondos claros (WCAG AA). También puedes cambiar el tamaño del texto de toda la aplicación (de 90% a 140%).

### Administración de disposiciones de teclado

Puedes gestionar múltiples disposiciones de teclado:

- **Crear** una nueva disposición basada en la disposición KA360 por defecto
- **Duplicar** una disposición existente para modificarla
- **Editar teclas** en su propia pantalla, con el teclado completo a la vista: carácter, valor con Mayús y con AltGr, o una tecla especial
- **Asignar teclas que faltan:** la aplicación te pide los signos que aún no tienen tecla, como `¿ ? ¡`; los escribes y señalas su tecla en el dibujo
- **Seleccionar** la disposición activa para la práctica
- **Importar/Exportar** disposiciones en formato JSON
- **Restaurar** una disposición a sus valores KA360 por defecto
- **Eliminar** disposiciones personalizadas

Cada disposición mantiene su propio progreso de curso adaptativo. Al cambiar de disposición, se restaura el progreso asociado o se inicia una nueva evaluación inicial.

### Registro de actividad

Un registro cronológico local que captura eventos importantes sin telemetría externa:

- Cambios de configuración
- Inicio y fin de sesiones de práctica
- Importación y exportación de respaldos
- Operaciones de borrado de datos
- Creación/eliminación de disposiciones

Visible desde Configuración > Privacidad y datos > Registro de actividad.

### Borrar datos

En Configuración > Privacidad y datos > Borrar datos…, con confirmación explícita:

- **Borrado selectivo** por categoría: progreso, evaluaciones, estadísticas, historial, preferencias, disposiciones y registro de actividad
- **Borrado completo** si marcas todas las categorías
- Confirmación mediante frase de seguridad visible (captcha de texto local)

---

## PWA (Aplicación Web Progresiva)

- **Instalable:** Manifiesto para agregar a la pantalla de inicio como aplicación independiente, también desde Configuración > General.
- **Offline completo:** Service Worker con estrategia Cache First — después de la primera carga, todos los recursos se sirven desde la caché local.
- **Actualizaciones controladas:** Cuando hay una nueva versión disponible, aparece un banner con las opciones **Actualizar ahora** y **Más tarde**. La actualización no se aplica sin tu consentimiento. También puedes buscarla en Configuración > General.

---

## Accesibilidad

- **Navegación por teclado:** Todos los controles son accesibles mediante teclado con estados de foco visibles.
- **Contraste WCAG AA:** Relación de contraste mínima de 4.8:1 en todos los modos de tema.
- **ARIA:** Uso de roles, propiedades y estados ARIA apropiados en paneles, botones, diálogos y la barra de progreso de carga.
- **Semántica HTML:** Uso de elementos semánticos (`<nav>`, `<main>`, `<section>`, `<button>`, etc.) antes que ARIA cuando es posible.
- **Reduced motion:** Soporte para `prefers-reduced-motion`.
- **Live regions:** Notificaciones con `aria-live="polite"` para no interrumpir al lector de pantalla.
- **Atajos de teclado documentados** y visibles en los controles (Enter, Esc, combinaciones Alt).

---

## Flujo de aprendizaje recomendado

1. **Bienvenida** → Explora la interfaz y familiarízate con los cuatro paneles.
2. **Diagnóstico inicial** → La aplicación te guiará para escribir texto diagnóstico. Solo relájate y escribe como lo harías normalmente.
3. **Revisa tu clasificación** → Ve a **Progreso** → **Recorrido** para ver las lecciones disponibles.
4. **Aprendizaje** → Selecciona una lección, presiona `Ctrl+Enter` o haz clic en `Empezar` y escribe el texto mostrado.
5. **Evaluación** → Al completar el texto, revisa el resultado y la tecla que más fallaste.
6. **Repite o avanza** → Si aprobaste, pasa a la siguiente lección. Si no, repite para consolidar.
7. **Práctica** → Sigue el curso guiado para reforzar con palabras reales las letras que fallas.
8. **Progreso** → Mira tus minutos por día, tu racha, tu tendencia y las teclas que más te cuestan ahora. **Practicar estas teclas** abre un refuerzo para ellas sin cambiar tu paso de **Práctica**.
9. **Ajusta configuración** → Explora el sonido, los temas y otras preferencias en Configuración.

---

## Atajos de teclado

| Atajo | Acción |
| ----- | ------ |
| `Ctrl+Enter` (`⌘+Enter` en macOS) | Empezar o repetir la práctica |
| `Enter` | Confirmar la línea o la acción de un diálogo |
| `Esc` | Finalizar intento / Cerrar una hoja o un diálogo / Volver un paso en el editor de teclas |
| `Alt+F` | Lección anterior (Retroceder) |
| `Alt+H` | Lección siguiente (Avanzar) |
| `Ctrl+Shift+D` | Alternar consola de depuración (solo en versiones con consola de depuración) |

---

## Solución de problemas

| Problema | Posible causa | Solución |
| -------- | ------------- | -------- |
| La aplicación no carga sin conexión | Service Worker no instalado | Carga la aplicación al menos una vez con conexión |
| El progreso se pierde al recargar | `LocalStorage` corrupto o lleno | Abre Configuración → importa un respaldo previo |
| No se puede iniciar práctica | Lección bloqueada | Completa la lección anterior con los criterios mínimos |
| El teclado visual no coincide | Disposición incorrecta | Ve a Configuración → Teclado → selecciona o importa la disposición correcta |
| No puedes escribir un signo, como `¿` o `¡` | El signo no tiene tecla en tu disposición | Ve a Configuración → Teclado → **Asignar teclas que faltan** |
| No se puede importar respaldo | Archivo inválido o manipulado | Solo usa respaldos exportados por esta misma aplicación |
| La frase de contraseña no funciona | Frase incorrecta o datos corruptos | No hay recuperación posible. Debes borrar los datos locales desde las herramientas de desarrollo del navegador |
| No se escuchan sonidos | Sonido deshabilitado o volumen bajo | Ve a Configuración → Práctica → Sonido, verifica que esté activado y usa la prueba de sonido |

---

## Limitaciones conocidas

- El progreso está atado al navegador y perfil de usuario. Cambiar de navegador o computadora no transfiere los datos.
- No hay sincronización entre dispositivos.
- No hay perfiles multiusuario.
- No hay actualizaciones automáticas de contenido (requiere una nueva versión del build).
- Sin conexión, no se pueden cargar nuevos recursos (el Service Worker solo entrega lo que ya está en caché).
- La frase de contraseña es irrecuperable — no existe función "olvidé mi contraseña".
- Los datos residen en `LocalStorage` que tiene un límite de ~5–10 MB por origen.

---

## Licencia

Proyecto educativo y de uso personal, bajo Licencia MIT.
