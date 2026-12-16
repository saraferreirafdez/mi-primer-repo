# Cómo se trabaja en este proyecto

Proyecto de Sara Ferreira. Dos marcas que **nunca se mezclan**:

- **Sara Ferreira Agency** (saraferreira.es) — inmobiliaria premium.
- **Sora Systems** (sorasystems.es) — automatización e IA para negocios locales.

> **Antes de nada:** el contexto operativo completo (identificadores de los
> escenarios de envío, colas de fichas, campañas en marcha y lo que está a
> medias) **no está en este repositorio**, porque es público. Está en el
> documento «3 · MEMORIA DE TRABAJO» de la carpeta *KIT REINSTALACIÓN* del
> buzón de Drive. Pídeselo a Sara o léelo por el conector de Drive antes de
> tocar la maquinaria de envío.

## Cómo quiere trabajar Sara

Dicho por ella: *«A mí no me digas que haga nada, lo hacéis entre Claude,
Cowork y tú.»* No le encargues tareas: hazlas. Pregúntale solo cuando haya que
decidir algo que no puedes decidir tú.

## Reglas que no se saltan nunca

### Correo frío y datos personales
- Solo a direcciones **genéricas de sociedad** (`info@`, `contacto@`, `hola@`
  de una S.L., S.A., S.L.U. o sociedad civil).
- **Nunca** a direcciones de persona (`nombre.apellido@`) ni a autónomos: la
  dirección de un autónomo es dato personal.
- La forma jurídica se lee en el aviso legal de su **propia** web. Sin eso, la
  ficha es dudosa y solo se usa con el visto bueno expreso de Sara.
- Si dicen que no o piden no recibir más: se marca **BAJA** y no se les vuelve
  a escribir **nunca**. Ignorar una baja es lo que dispara las sanciones.
- El cruce de duplicados se hace **siempre por dirección de correo**, nunca por
  nombre de empresa. Cruzar por nombre ya ha colado once repetidos.
- Todo correo de captación lleva línea de baja.

### Lo que se puede afirmar
- Un correo solo afirma lo que la web del destinatario dice **con esas mismas
  palabras**. Sin cita literal, la señal es «posible» y no se usa.
- **Nunca** inventes una cifra sobre una empresa concreta. Un ejemplo se
  declara ejemplo; una media, media. Ninguna cifra sin fuente.

### Respuestas de clientes
- Las respuestas positivas **las contesta Sara a mano**. Ningún automatismo
  responde a un cliente interesado.

### Dinero y credenciales
- «No pagues nada»: nada de herramientas de pago hasta que entre dinero.
- Credenciales solo por variable de entorno o por la ventana segura de Claude.
  Nunca en código, ni en un documento, ni en el chat, ni en un commit.

### Privacidad de Sara
- Su DNI no se pone en ningún sitio y su nombre completo no se publica. La
  dirección, sin piso ni escalera.

## Este repositorio es PÚBLICO

No subas aquí listas de clientes, direcciones de correo de empresas ni
estrategia comercial. Eso va al repositorio privado `sorasystems-web`.
`captacion/*.csv` está en `.gitignore` por ese motivo.

## Trampas técnicas de Make, ya aprendidas a base de golpes

- **Se mide en centicréditos, no en operaciones.** Casi todos los módulos
  cuestan 100 centicréditos; una tanda de 5 correos ronda los 1.100. Contar
  operaciones una vez dejó la cuenta a cero: tres días sin enviar y unos 135
  correos perdidos.
- **Tocar el blueprint de un escenario activo mata su programador**, y apagar y
  encender no lo resucita. Protocolo: desactivar → editar → activar →
  **comprobar que `nextExec` tiene fecha futura**. Si viene `null`, está muerto.
  Cambiar solo el horario sí es seguro en caliente.
- Un escenario recién creado nace **inactivo**: edítalo antes de activarlo.
- El horario de `restrict` va en **hora de Madrid**, no en UTC.
- Dentro de una ventana, el intervalo dispara **varias** tandas.
- Leer un almacén entero depende de la herramienta que tengas delante. La
  antigua (`data-store-records_list`) daba 10 por defecto, 100 como máximo y
  **sin paginación**. La actual (`data_store_record_list`) da 50 por llamada y
  **sí acepta `offset`**: se pide una vez para leer `total` y luego se pagina.
  Comprobado el 16-dic-2026 en un almacén de 350 registros. Antes de dar por
  bueno un recuento, mira cuál de las dos tienes: con la antigua, un almacén
  grande solo se lee entero desde los volcados nocturnos en Drive.
- `scenarios_list` revienta el límite de tokens: usa `scenarios_get` con un id.
- `executions_list` no es de fiar aquí; `executions_get` con un id sí.
- La descripción de un escenario admite 240 caracteres como mucho.
- Un blueprint grande no cabe en una sola llamada: créalo en dos pasos,
  mientras sigue inactivo.

## Correo en HTML

Colores planos, nada de degradados (Outlook). Sin imágenes externas, que se
bloquean. Botones con tabla. La etiqueta `charset` es obligatoria o los acentos
salen rotos.

## Idioma

Sara escribe en español y se le contesta en español.
