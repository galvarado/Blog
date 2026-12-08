+++
comments = "true"
date = 2026-12-07T10:00:00Z
image = "/uploads/mempalace.png"
tags = ["ai", "llm", "context-engineering", "agentes", "mcp"]
title = "MemPalace: un palacio de memoria para tus agentes de IA (y lo que hay detrás de sus benchmarks)"
+++

**¿Cuántas veces le has tenido que explicar a tu asistente de IA algo que ya habían discutido?**

Abres una sesión nueva en Claude Code para seguir con un proyecto. El agente va, busca el contexto, encuentra lo que se discutió antes... y aun así termina tomando decisiones que no van en la misma línea. Cambia un patrón que ya se había acordado, propone algo que ya se había descartado por una razón concreta, o resuelve un detalle del módulo de pagos con un criterio distinto al que tanto costó definir.

Lo frustrante no es que no tenga la información, es que teniéndola no parece aplicar el mismo juicio. No estamos empezando un proyecto nuevo, pero a veces se siente como si lo estuviéramos haciendo.

Esto tiene que ver con la diferencia entre la ventana de contexto de un modelo y una memoria de largo plazo. La ventana de contexto le permite trabajar con lo que tiene a mano en ese momento, pero no garantiza que conserve lo aprendido entre sesiones ni que pueda recuperar todos los detalles después de una compactación. Y encontrar un fragmento del pasado no es lo mismo que reconstruir el criterio con el que se tomó esa decisión.

<img src="/uploads/contexto-activo-memoria-largo-plazo.png" alt="Contexto activo y memoria de largo plazo: la ventana de contexto contiene la información de la sesión actual y no garantiza recordar otras sesiones ni todos los detalles tras una compactación; la memoria de largo plazo conserva información fuera de la sesión para recuperarla después. Recuperar un fragmento («No usar GraphQL») no es lo mismo que entender la decisión: sus razones, alternativas y evidencia." style="max-width: 560px; width: 100%; display: block; margin: 1.5rem auto;">

Una herramienta que me parece interesante para abordar este problema es [MemPalace](https://github.com/MemPalace/mempalace), un proyecto open source que ha llamado bastante la atención este año. Quiero hablar de cómo funciona, cómo podemos integrarlo a nuestro flujo de desarrollo con agentes y qué tanto hay de cierto detrás de los resultados que presenta.

## La memoria como parte del context engineering

Durante mucho tiempo hablamos de *prompt engineering*, principalmente de cómo redactar las instrucciones para obtener mejores respuestas de un modelo. Pero cuando empezamos a trabajar con agentes que leen archivos, ejecutan comandos y toman decisiones durante varias horas, aparecen problemas que no se resuelven únicamente mejorando el prompt.

Por ejemplo, si le pido a un agente implementar una nueva funcionalidad, me importa que conozca las decisiones de arquitectura que ya tomamos, que entienda las restricciones del proyecto y que pueda consultar lo que discutimos en sesiones anteriores. Tampoco quiero cargarle toda la documentación y el historial del proyecto cada vez que le asigno una tarea.

Eso es parte de lo que hoy conocemos como *context engineering*. Andrej Karpathy lo describe como el trabajo de elegir la información adecuada para el siguiente paso del modelo. En su guía sobre [context engineering para agentes](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), Anthropic también explica que la ventana de contexto es un recurso limitado. Conforme agregamos información, al modelo le puede resultar más difícil identificar y utilizar la que realmente necesita. A este fenómeno se le conoce como *context rot*.

Hay cuatro estrategias que ayudan a entender cómo manejar el contexto:

<img src="/uploads/estrategias-contexto-blog.png" alt="Las cuatro estrategias de context engineering: escribir, seleccionar, comprimir y aislar" style="max-width: 560px; width: 100%; display: block; margin: 1.5rem auto;">

Estas ideas se relacionan con un par de temas que ya he abordado en el blog. Cuando hablé de [tokens en LLMs](/post/que-son-los-tokens-en-llms-tiktokenizer/), vimos el costo que implica enviar información al modelo. En el artículo sobre [capa semántica](/post/capa-semantica-para-llms/), expliqué por qué necesita conocer el contexto de negocio para interpretar correctamente los datos.

Con MemPalace podemos explorar otra parte del mismo problema: cómo conservar el conocimiento que generamos al trabajar y recuperarlo cuando vuelve a ser útil.

## ¿Qué es MemPalace?

MemPalace es una herramienta de memoria local para asistentes de IA. Permite indexar las conversaciones que tienes con un agente y los archivos de tus proyectos para después recuperar información mediante búsquedas semánticas.

<img src="/uploads/mempalace-infografia.png" alt="Qué es MemPalace: memoria local sin API key, conserva el texto original (verbatim), almacenamiento flexible con ChromaDB por defecto y soporte para SQLite, Qdrant, Milvus, pgvector y Rust. Licencia MIT, Python y servidor MCP." style="max-width: 560px; width: 100%; display: block; margin: 1.5rem auto;">

### ¿De dónde viene el nombre?

El nombre hace referencia al método de loci, también conocido como el palacio de la memoria. Esta técnica consiste en asociar información que queremos recordar con lugares de un edificio imaginario.

En MemPalace, esta metáfora se utiliza para organizar el contenido:

<img src="/uploads/mempalace-palacio.png" alt="El palacio de la memoria en MemPalace: las wings (alas) son personas o proyectos, los rooms (cuartos) son temas dentro de un ala, como auth, billing o deploy, y los drawers (cajones) guardan fragmentos de código, documentación y conversaciones." style="width: 100%; display: block; margin: 1.5rem auto;">

Imagina que trabajas en tres proyectos. Cada uno tendría su propia ala. En el proyecto de una API podrías tener cuartos llamados `auth`, `billing` o `deploy`, donde se almacenan fragmentos de código, documentación y conversaciones relacionados con esos temas.

Es una forma bastante intuitiva de organizar la información. Más adelante veremos qué implica realmente esta estructura desde el punto de vista técnico.

## ¿Por qué conservar el texto original?

Esta es, para mí, una de las decisiones más interesantes de MemPalace.

Una forma habitual de implementar memoria para agentes es pedirle a un LLM que extraiga los hechos importantes de una conversación y guardar solo eso. Ahorra espacio, pero tiene un problema: en el momento de guardar todavía no sabemos qué vamos a necesitar dentro de dos semanas.

Con el ejemplo de GraphQL se ve claro. La conclusión sobrevive al resumen; las razones, no necesariamente.

<img src="/uploads/mempalace-resumen-vs-verbatim.png" alt="Memoria basada en resúmenes contra memoria verbatim: con resúmenes, un LLM guarda solo «Decidimos no utilizar GraphQL» y las razones pueden perderse; MemPalace indexa los fragmentos originales (problemas de caché en el CDN, limitaciones de una librería, resultados del benchmark) y los recupera cuando se pregunta por qué se descartó GraphQL." style="width: 100%; display: block; margin: 1.5rem auto;">

MemPalace evita esa apuesta: guarda los fragmentos originales y decide qué es relevante hasta que llega la pregunta.

Esto se relaciona con algo que mencioné en el artículo sobre [tokens](/post/que-son-los-tokens-en-llms-tiktokenizer/). Si podemos resolver una parte del problema sin hacer una llamada al modelo, conviene considerar esa alternativa.

## Cómo organiza la memoria

Obviamente, no tendría mucho sentido conservar todas las conversaciones para después enviárselas completas al agente. MemPalace organiza la memoria en cuatro capas, agrupadas en dos momentos:

- **Al iniciar la sesión:** L0 (lo que tú escribes sobre ti y tu forma de trabajar) y L1 (una síntesis de lo más relevante del palacio). Juntas forman el *wake-up*, de unos 600 a 900 tokens.
- **Cuando hace falta:** L2 (el contexto de un proyecto o tema) y L3 (la búsqueda semántica sobre todo el palacio).

Así, el agente arranca con poco contexto y agrega solo lo que la tarea pide.

También cuenta con un grafo de conocimiento temporal en SQLite. Esto permite registrar relaciones entre entidades y asociarlas a periodos de validez. Por ejemplo, no es lo mismo saber que un servicio usa Redis que saber que lo utilizó hasta marzo y que posteriormente cambió de tecnología.

## Instalación y uso

Una de las formas recomendadas de instalar MemPalace es con `uv`:

```bash
uv tool install mempalace
```

También se puede instalar con `pipx install mempalace`, con `pip` dentro de un entorno virtual o utilizando la imagen de Docker `ghcr.io/mempalace/mempalace`. Requiere Python 3.10 o superior.

Para comenzar, podemos inicializar el palacio sobre un proyecto:

```bash
mempalace init ~/projects/myapp
```

MemPalace utiliza la estructura de directorios para identificar los cuartos. Durante la inicialización también podemos elegir el modelo de embeddings. Si trabajas con documentación o conversaciones en español, conviene considerar `embeddinggemma`, que es multilingüe y ocupa aproximadamente 300 MB. La alternativa más ligera es `minilm`, de unos 30 MB, orientado al inglés.

Después podemos indexar tanto los archivos del proyecto como las sesiones de Claude Code:

```bash
# Archivos del proyecto
mempalace mine ~/projects/myapp

# Sesiones de Claude Code
mempalace mine ~/.claude/projects/ --mode convos
```

Una vez que tenemos información indexada, podemos realizar búsquedas en lenguaje natural:

```bash
mempalace search "por qué dejamos de usar GraphQL"
```

Y para revisar el contexto que recibiría el agente al iniciar una sesión, podemos ejecutar:

```bash
mempalace wake-up
```

### Integración con Claude Code

MemPalace incluye un servidor MCP que permite al agente consultar la memoria sin que nosotros tengamos que ejecutar manualmente cada búsqueda.

El comando `mempalace mcp` nos indica cómo configurarlo. Para Claude Code sería:

```bash
claude mcp add mempalace -- mempalace-mcp
```

Hay otra opción que me parece especialmente interesante desde la perspectiva del manejo de contexto: `mempalace-light`. Esta versión agrupa las operaciones en tres herramientas y, según el proyecto, reduce aproximadamente un 92% los tokens necesarios para describirlas en el esquema MCP.

```bash
claude mcp add mempalace-light -- mempalace-light-mcp
```

Otro detalle que conviene tener en cuenta es la conservación de las sesiones. El README de MemPalace menciona que Claude Code elimina las sesiones locales después de 30 días. Si queremos conservar ese historial, podemos configurar los [hooks de autoguardado](https://mempalaceofficial.com/guide/hooks.html), disponibles para Claude Code, Codex y Cursor. Sirven para guardar las conversaciones periódicamente y antes de una compactación del contexto.

## ¿Cómo encaja MemPalace en el context engineering?

Para verlo con algo concreto, sigamos la vida de una sola decisión: la de no usar GraphQL. Es la misma discusión del ejemplo anterior, y en su recorrido aparecen las cuatro estrategias que mencioné al principio del artículo.

**1. La discusión termina y se guarda (escribir).** Pasamos una tarde con el agente evaluando alternativas, revisando el problema de caching en el CDN y corriendo un benchmark. Al cerrar la sesión, o justo antes de que el contexto se compacte, el hook de MemPalace guarda la conversación tal cual. Nadie tuvo que pedirle a un LLM que decidiera qué era importante.

**2. Queda en su lugar (aislar).** La conversación termina en el ala del proyecto, dentro de un cuarto como `api`. Si mañana trabajo en otro proyecto, esa discusión no se mezcla con lo que estoy haciendo ahí.

**3. Semanas después, el agente arranca ligero (comprimir).** Abro una sesión nueva. El agente no recibe todo el historial del proyecto, solo el *wake-up* de las capas L0 y L1: unos cientos de tokens con lo esencial. La discusión completa sigue en el palacio, pero no ocupa espacio en la ventana.

**4. Alguien vuelve a proponer GraphQL (seleccionar).** Ahora sí, el agente busca en la memoria y recupera los fragmentos de aquella tarde: el problema con el CDN, la librería que no funcionó, los números del benchmark. No trae todo lo que hablamos ese día, solo lo que sirve para esta pregunta.

Hay un quinto detalle que es fácil pasar por alto: **las herramientas también ocupan contexto**. Cada servidor MCP que conectamos le describe sus herramientas al agente, y esas descripciones viajan en la ventana aunque nunca se usen. Por eso existe `mempalace-light`: tres herramientas en lugar de decenas, con el mismo acceso a la memoria.

En cuanto a la memoria, prefiero tener disponible la información original y ser cuidadoso con lo que recupero. El almacenamiento de texto suele ser barato en comparación con el costo de procesar grandes cantidades de información con un LLM. Eso no significa que tengamos que guardar absolutamente todo sin considerar la sensibilidad de los datos, sino que no necesariamente debemos eliminar detalles por el simple hecho de que hoy no los necesitamos.

## Hablemos de los benchmarks

La cifra que más destaca en el repositorio es **96.6% de R@5 en LongMemEval**, sin llamadas a una API. Antes de tomarla como garantía, conviene separar qué mide y qué no.

**Qué mide.** LongMemEval evalúa memoria de largo plazo: historiales largos de conversación y preguntas cuya respuesta está en alguna sesión anterior. R@5 (*recall at 5*) indica si, entre los cinco fragmentos recuperados, aparece la evidencia necesaria.

**Qué no mide.** Si el modelo respondió bien. Un 96.6% de R@5 no equivale a 96.6% de respuestas correctas: el agente puede recuperar el fragmento correcto y aun así interpretarlo mal.

Con eso en mente, estos son los resultados de R@5 que publica el README:

<div class="stat-cards">
  <div class="stat-card">
    <span class="stat-value">96.6%</span>
    <span class="stat-label">Búsqueda semántica pura</span>
    <span class="stat-note">Sin LLM</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">98.4%</span>
    <span class="stat-label">Híbrido</span>
    <span class="stat-note">En 450 preguntas no usadas para ajustarlo</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">≥99%</span>
    <span class="stat-label">Híbrido + reranking</span>
    <span class="stat-note">Requiere un LLM</span>
  </div>
</div>

Hoy el README es bastante transparente: explica que ya no anuncia un 100% porque esa cifra se alcanzó revisando errores específicos del benchmark, y retiró las comparaciones directas con otros sistemas. Pero no siempre fue así, y las críticas que recibió el proyecto al hacerse popular valen la pena.

## ¿Qué tanto aporta realmente la estructura del palacio?

Cuando el proyecto se hizo popular, una auditoría pública ([issue #29](https://github.com/MemPalace/mempalace/issues/29)) y después un [preprint de Dey y Viradecha](https://arxiv.org/abs/2604.21284) revisaron el código. El hallazgo principal cabe en una frase: **el palacio es una forma de organizar, no la razón de los resultados.**

En la implementación analizada, todo vive en una sola colección de ChromaDB. Las alas y los cuartos son metadatos para filtrar, no una estructura nueva de almacenamiento.

Según el paper, los mantenedores reconocieron los seis puntos de la auditoría. Resumidos:

- **96.6% de recall** → se logra igual sin alas ni cuartos: basta el texto original y los embeddings por defecto de ChromaDB.
- **"+34% gracias al palacio"** → es filtrado por metadatos, algo estándar en bases vectoriales.
- **100% en LongMemEval** → requirió varias rondas de reranking con un LLM, algo que no se aclaraba.
- **100% en LoCoMo** → usaba `top_k=50`, casi la conversación completa. Con un valor razonable: 60.3% (búsqueda pura) u 88.9% (híbrido).
- **AAAK, "30x sin pérdida"** → sí pierde información: el recall baja de 96.6% a 84.2%.
- **Detección de contradicciones** → era deduplicación por coincidencia exacta.

La conclusión de los autores es justa: hay una idea útil detrás de MemPalace, pero las primeras afirmaciones exageraban lo que aportaba.

## Entonces, ¿vale la pena utilizarlo?

En mi opinión, sí. No por la metáfora ni por los porcentajes, sino porque resuelve un problema real: conservar el razonamiento detrás de las decisiones, no solo la conclusión. Y lo hace de forma local, con MCP y sin perder sesiones.

Pero una memoria también recuerda decisiones que ya cambiaron. Por eso la trato como evidencia, no como verdad.

La fuente de verdad es el **contexto declarativo**: el conocimiento crítico del proyecto escrito en archivos que se revisan y se versionan junto con el código.

- **AGENTS.md:** reglas del agente y convenciones del repositorio.
- **SPEC.md:** alcance y criterios de aceptación de la tarea.
- **ADRs:** decisiones de arquitectura y sus motivos.
- **Skills y tests:** procedimientos reutilizables y comportamiento verificable.

El contexto declarativo dice qué hacer y bajo qué restricciones. MemPalace responde otra pregunta: *¿qué aprendimos en el camino?* Lo que recupera la memoria se contrasta con el código y los ADRs vigentes antes de reutilizarse, y cuando una decisión se vuelve importante, se documenta en un ADR en lugar de quedarse solo en una conversación.

En mi caso es una pieza de un stack más amplio, junto con herramientas para entender la estructura del código, consultar documentación según la versión y filtrar ruido de la terminal. Pero de eso hablaré en otros posts.

Si decides probarlo, instálalo solo desde sus fuentes oficiales: [github.com/MemPalace/mempalace](https://github.com/MemPalace/mempalace), el paquete `mempalace` en PyPI o [mempalaceofficial.com](https://mempalaceofficial.com/). Y guarda decisiones validadas, nunca secretos.

**La autonomía de un agente necesita conocimiento verificable.**

## Referencias

- [Repositorio oficial de MemPalace](https://github.com/MemPalace/mempalace)
- [Documentación oficial](https://mempalaceofficial.com/)
- [Spatial Metaphors for LLM Memory: A Critical Analysis of the MemPalace Architecture (arXiv:2604.21284)](https://arxiv.org/abs/2604.21284)
- [Effective context engineering for AI agents – Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [MemPalace: Local, Verbatim, Long-Term Memory for AI Coding Assistants – Better Stack](https://betterstack.com/community/guides/ai/mempalace-ai-memory/)
