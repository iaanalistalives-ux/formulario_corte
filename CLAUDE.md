# CLAUDE.md — Corte: Eficiencia e Incentivos (formulario_corte)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta. **Corte es el proyecto piloto de la migración a SQL Server.**

## Qué hace
- `index.html` — **registro del día** (desde el 03/11/2026 con la estructura de Acabados: arriba lo fijo —Fecha, Semana N°, Tipo, Estado de la semana y botón **Cerrar semana**— y debajo pestañas por tipo con "‹ Anterior / Siguiente ›", Guardar siempre visible y punto rojo en la pestaña con faltantes). Tres tipos:
  - `MANUAL` (Manual de Corte): colaborador, operaciones con cantidad y minutos trabajados reales.
  - `CORTE_PAÑO`: uno o dos colaboradores con sus minutos y las operaciones del bloque (la eficiencia es del bloque).
  - `MODULO` (MÓD-1, MÓD-2, MÓD-3): operarios con minutos trabajados e improductivos (una vez por día), O/C con estilo, prendas y T. STD por pieza, y operaciones sueltas.
  - Cada guardado lleva un `token` para no duplicar ("Ya estaba guardado… No se duplicó"). Debajo, "Lo que va de la semana" por colaborador.
- `dashboard_corte.html` lleva el botón **＋ Registrar** (desde el 05/11/2026; reemplaza al enlace "Formulario"): abre `index.html?embebido=1` en una ventana encima (modal, completa en celular). Consulta `corte_puede_escribir_`; sin permiso sale gris "Solo para quien registra". Lo guardado queda en la semana abierta y se sigue al volver a entrar hasta Cerrar semana; el dashboard se actualiza solo tras cada guardado y al cerrar. Pide "¿Salir sin guardar?" si hay datos escritos.
- `dashboard_corte.html` — **"CORTE — Eficiencia e Incentivos"**: semana y tipo; pestañas Real vs. Sistema, Semana a semana y Detalle por colaborador; KPIs de EF real, EF sistema, incentivo real, incentivo sistema y diferencia. Avisa si la semana no tiene cargado el extracto del sistema. Excel LIVES e Imprimir.
- Botón **Panel de Corte** del dashboard (03/12/2026): abre `panel_corte.html?embebido=1` en ventana; avisa si hay algo sin guardar y el dashboard se actualiza al cerrar. Quién lo ve: interruptor `COD-PAN`, que también cierra el link directo del panel. Guardar conserva `corte_puede_escribir_`.
- `panel_corte.html` — **panel**: Registros de la semana (corregir y anular con motivo; nada se borra), Planilla semanal EF real vs. EF sistema (reemplaza a la pestaña PLANILLA_CORTE del Sheet), Personal y operaciones (catálogos) y, solo administración, **Sistema (BD_MINTRAB)**: se pega el texto copiado del Excel del SIGE (desde Cod.Linea hasta Incentivo Semanal, 7 días × minutos, eficiencia e incentivo), se revisa y se sube la semana (si existe, se reemplaza completa).

## Integrantes fijos y pestaña Sistema (desde el 03/11/2026, pedido de Lady)
- Tarjeta "Integrantes" bajo la fecha: quién está en Manual de Corte, Corte Paño y cada MÓD-1/2/3. Quedan para toda la semana desde el primer día; "Cambiar integrantes" aplica desde la fecha puesta arriba hasta que se cambie (tabla `corte_asignaciones`, acciones `integrantes` y `asignarIntegrantes`; una semana cerrada lo rechaza). Corte Paño y Módulos se prellenan; Manual muestra botones con la lista de la semana.
- Colaboradores y operaciones se escriben por código y sale el nombre / la descripción con su T. STD (también se puede elegir de la lista desplegable). Solo valen códigos del tipo que corresponde.
- Pestaña "Sistema" en cada tipo: vista previa de lo que se está digitando (min. producidos, trabajados, improductivos, EF) y cuadro lunes–domingo por persona con min. producidos, trabajados, improductivos (Módulos), EF e incentivo real, EF del sistema (extracto BD_MINTRAB) y la diferencia. Lee `eficiencias`, `registros` y `resumenSemana`.

## Cierre de semana (desde el 03/11/2026)
- Cada semana nace abierta; quien registra (Lady) la cierra cuando termina, el lunes o el día que haga falta (pueden estar abiertas dos semanas). Para cerrar hacen falta registros y el extracto BD_MINTRAB de esa semana; no se cierra dos veces.
- Al cerrar se archiva EF e incentivo por colaborador (`corte_hist_persona_semana`) y la semana queda bloqueada: registrar, corregir, anular y subir el extracto la rechazan. Solo administración reabre (`reabrirSemana`, con motivo; queda en `corte_bitacora`).
- Acciones: `cerrarSemana`, `reabrirSemana`, `semanasCerradas`, `estadoSemana`, `histSemana`. Tabla de estado: `corte_semanas`.
- Dashboard: el selector rotula cada semana "en vivo" o "🔒 cerrada"; una semana cerrada se lee del archivo fijo (`histSemana`), no del cálculo en vivo. Panel: muestra si la semana está abierta o cerrada, bloquea Corregir/Anular y trae "Reabrir semana" solo para administración.

## Cálculo (lo hace la base)
- EF = minutos producidos ÷ minutos trabajados. Minutos producidos = cantidad × T. STD vigente al guardar (cada registro guarda su T. STD; cambiar la categoría de una persona sí recalcula todas las semanas).
- MODULO: EF del módulo por día = producción ÷ (minutos trabajados − improductivos), asignada a cada persona según sus minutos.
- Incentivo diario = % de la tabla de incentivos según la EF del día × básico de la categoría ÷ 30. Bajo 55 % no hay incentivo; desde 90 % se paga el máximo.
- EF Sistema solo cuenta los días que también tienen registro digitado. En el dashboard las sumas son ponderadas.

## Base de datos (Supabase lives-datos)
- Una sola puerta: `corte_api(p_accion, p)`.
  - Leer: `listas`, `catalogos`, `resumenSemana` (por `fecha` o `semana`), `semanasDisponibles`, `eficiencias`, `registros`, `mintrabSemanas`, `mintrabSemana`.
  - Registrar: `guardarManual`, `guardarCortePano`, `guardarModulo`, `corregir`, `anular`, `guardarPersona`, `guardarOperacion`, `subirMintrab`.
- Tablas: `corte_semanas`, `corte_hist_persona_semana`, `corte_registros`, `corte_registro_personas`, `corte_registro_operaciones`, `corte_registro_oc`, `corte_personal`, `corte_operaciones_std`, `corte_incentivos`, `corte_bd_mintrab`, `corte_bitacora` (antes y después de cada cambio). Vistas de cálculo `corte_v_eficiencias` y `corte_v_ef_semana`.
- Los scripts SQL (C01, C02 v2, C04) no están en este repo. No usa Storage.
- Al 21/10/2026 todavía no hay registros guardados (solo catálogos).

## Quién la usa
Según las entradas por el portal de los últimos 30 días al 21/10/2026: 1 persona (Ingeniería en Corte), además de quien digita.

## Quién puede registrar
- Lo decide la base: `corte_puede_escribir_` (registrar, corregir, anular, catálogos) y `corte_puede_sistema_` (subir BD_MINTRAB), con la tabla `permisos`. `catalogos` devuelve `puedeEscribir` y `esAdmin` para mostrar u ocultar botones.
- A Sistemas: esas dos funciones son las piezas que reemplazan con su seguridad.

## Pendientes vistos al escribir esto (21/10/2026)
- Falta el paquete para Sistemas en el repo (script SQL Server, contrato de cada acción, diferencias con Postgres).
- `corregir` no lleva token de no-duplicado.

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `index.html`, `panel_corte.html`, `dashboard_corte.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `COD-`, `COR-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.
