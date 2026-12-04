# IuraNovit

**Castellano** · [English](README.en.md)

**Plataforma de inteligencia artificial para estudios jurídicos de la Argentina. En producción.**
[iuranovit.ar](https://iuranovit.ar)

> El código de IuraNovit es privado. Este repositorio presenta el producto, su arquitectura y las decisiones de diseño, sin código.

Su asistente se llama **Clara**: conversa con el abogado, lee sus expedientes, busca en la ley y la jurisprudencia y redacta escritos listos para revisar y firmar. El modelo redacta; el sistema verifica cada cita, cada artículo y cada fecha antes de que la respuesta llegue al abogado.

### Video: una liquidación previsional, de la sentencia al escrito

https://github.com/user-attachments/assets/f035f8b6-d425-4015-ae95-e2f029020b50

<p>
<img src="https://github.com/user-attachments/assets/bd9d1cfe-cd6f-41ee-88e0-90ca5372e2da" width="24%" alt="Se leen los criterios de la sentencia, cada uno con su cita">
<img src="https://github.com/user-attachments/assets/d489173a-34d6-4650-9315-6cf84033ddf4" width="24%" alt="Se lee el Detalle del beneficio de ANSES">
<img src="https://github.com/user-attachments/assets/c9f3d97c-58c5-4594-a52e-6a3a1a6dfc5a" width="24%" alt="Resultado de la liquidación">
<img src="https://github.com/user-attachments/assets/29e29734-1222-4f82-9d89-f367fa9542a1" width="24%" alt="Escrito Presenta liquidación">
</p>

<sub>Simulación con datos ficticios. De izquierda a derecha: criterios de la sentencia con su cita, lectura del Detalle del beneficio, resultado y escrito «Presenta liquidación».</sub>

### Video: oficios desde el despacho, con la transcripción del auto

https://github.com/user-attachments/assets/08bada9c-00bd-4bf6-974a-c832ac87c606

<p>
<img src="https://github.com/user-attachments/assets/db506be2-3715-4487-acbe-87f77b907372" width="24%" alt="El despacho que ordena el embargo">
<img src="https://github.com/user-attachments/assets/b88b13e0-f904-40cf-822d-d119bf4bda5c" width="24%" alt="El pedido a Clara">
<img src="https://github.com/user-attachments/assets/cee7ea4d-3f03-46d0-a4fa-e08102cd837a" width="24%" alt="Clara informa qué oficios hizo y qué falta completar">
<img src="https://github.com/user-attachments/assets/6c33f77c-4b9d-4cea-8bfa-fd66292b330e" width="24%" alt="Oficio al Registro de la Propiedad Inmueble">
</p>

<sub>Simulación con datos ficticios. De izquierda a derecha: el despacho que ordena el embargo, el pedido a Clara, los tres oficios con lo que falta completar, y el oficio al Registro de la Propiedad Inmueble con la parte pertinente del auto transcripta.</sub>

---

## En números

| | | Fecha |
|---|---|---|
| Fallos en el corpus | **82.205** | 04/12/2026 |
| Normas cargadas, artículo por artículo | **120** (14.239 artículos) | 03/12/2026 |
| Herramientas de Clara | **40** | 04/12/2026 |
| Tipos de escrito judicial | **25**, más demandas, contratos (14 tipos), oficios, testimonios y piezas del juicio ejecutivo | 04/12/2026 |
| Tests automáticos | **7.280** en el servidor y unos **1.330** en la interfaz | 04/12/2026 |
| Portales judiciales integrados | **2** (PJN y MEV) | 04/12/2026 |

Los fallos provienen de cinco fuentes públicas oficiales: la base JUBA de la Suprema Corte bonaerense, SAIJ, el portal de la Suprema Corte de Buenos Aires, la Corte Suprema de Justicia de la Nación y la Cámara de Apelaciones de Mar del Plata. Se cuentan por fallo distinto, no por fragmento indexado.

---

## Qué hace

### Clara, el asistente
- Responde consultas jurídicas leyendo el texto oficial de la ley y fallos reales, y cita cada fuente con un enlace para abrirla.
- Trabaja sobre la causa: si el abogado fija un expediente en la conversación, Clara conoce sus movimientos, sus despachos y lo que presentó cada parte.
- Lee los documentos que adjunta el abogado: PDF, Word, planillas, fotos y escaneos. Si no puede leer una página, lo dice.
- Redacta, edita y guarda escritos, demandas, contratos y oficios desde la conversación.
- Aprende la forma del estudio a partir de los modelos que el abogado le pide guardar, y aplica los criterios que el abogado le corrige.

### Redacción
- **Escritos judiciales:** 25 tipos, entre ellos contestación de demanda, apelación, expresión de agravios, recursos extraordinarios, medidas cautelares, incidentes, regulación de honorarios, amparo y carta documento. Cada uno sale con el encabezado del abogado, el vocativo y el código procesal del fuero de la causa, provincial o federal.
- **Demandas:** por formulario guiado o desde el chat, con estrategias por materia. Los datos que carga el abogado (partes, testigos, prueba, cronología) se copian tal cual: no se regeneran.
- **Lote de demandas:** a partir de una planilla, hasta ocho demandas iguales en una sola operación, una por fila.
- **Juicio ejecutivo:** control del título contra los requisitos de la ley, mandamiento de intimación de pago y oficios de embargo.
- **Oficios** armados desde el despacho que los ordena, con la transcripción fiel del auto; **testimonios** de resoluciones; **contratos** de catorce tipos.
- Editor de documentos con formato tipo Word, historial de versiones y descarga en Word.

### Ley y jurisprudencia
- Búsqueda de fallos por tema, materia y tribunal, con el enlace al fallo original cuando la fuente lo publica.
- Texto oficial de las principales normas nacionales y bonaerenses, artículo por artículo, con sus anexos, y el Código Civil y Comercial comentado.
- La normativa se actualiza sola cada tres meses y carga sólo las normas que cambiaron.

### Expedientes, plazos y agenda
- Sincronización nocturna con el Poder Judicial de la Nación (PJN) y con la Mesa de Entradas Virtual de la Provincia de Buenos Aires (MEV).
- Panel de novedades, lectura de cada despacho nuevo, historial de la causa, exportación del expediente en PDF y buscador de toda la cartera.
- Plazos procesales en días hábiles con el calendario judicial. Un plazo se propone sólo si sale de leer el despacho que lo fija, y el abogado lo confirma antes de que se anote.
- Aviso diario por correo, bitácora y agenda de cada causa, y gestión de casos con cliente, contraparte, documentos y estrategia.

### Cálculos
- **Liquidaciones previsionales:** haber inicial, movilidad y retroactivos con intereses. El sistema lee la sentencia y propone los criterios y la prescripción con su cita; el abogado los confirma. Genera el escrito «Presenta liquidación» con sus anexos en Excel y PDF.
- **Cálculos laborales:** indemnizaciones de la Ley de Contrato de Trabajo y actualización de capitales con el criterio del fallo «Barrios» de la Suprema Corte bonaerense, o con la tasa activa.

### Cuenta, cobro y conexiones
- Planes de suscripción con pago mensual por MercadoPago y prueba gratuita.
- Preparación de la factura C electrónica, que el abogado revisa y emite él mismo.
- Conexión opcional con Google Drive y Gmail para traer prueba y correos de la causa.

---

## Arquitectura

```mermaid
flowchart TB
    A["Abogado (navegador)"] --> UI["Interfaz web · React<br/>chat, editor tipo Word, causas, plazos, liquidaciones"]
    UI --> S["Servidor de aplicación · Java / Spring Boot"]

    subgraph S_INT["Servidor de aplicación"]
        direction TB
        AUTH["Autenticación y aislamiento por estudio"]
        ORQ["Orquestador de Clara<br/>40 herramientas + verificaciones"]
        DOM["Motores de dominio<br/>escritos, demandas, plazos, liquidaciones, cálculos"]
        JOBS["Tareas programadas<br/>sincronización, avisos, actualizaciones"]
        PAY["Pagos"]
        FAC["Facturación"]
    end

    S --- S_INT
    ORQ --> LLM["Modelos de lenguaje · Claude<br/>+ modelo de embeddings"]
    JOBS --> PORT["PJN · MEV"]
    JOBS --> SRC["Fuentes públicas de<br/>jurisprudencia y normativa"]
    PAY <--> MP["MercadoPago"]
    FAC --> ARCA["ARCA"]
    S_INT -. opcional .-> G["Google Drive y Gmail del abogado"]
    S_INT --> DB[("PostgreSQL + búsqueda vectorial<br/>operación del estudio y corpus jurídico")]
```

- **Un solo motor por cálculo.** La pantalla y Clara usan el mismo motor: una liquidación hecha desde el chat y una hecha desde el formulario dan el mismo resultado.
- **Búsqueda híbrida.** Combina similitud semántica con búsqueda de texto completo y fusiona los dos rankings.
- **Modelos según la tarea.** El modelo más capaz para el razonamiento jurídico y la redacción; uno liviano para títulos y resúmenes.
- **Seguridad.** Cada consulta se filtra por estudio; la sesión vive en una cookie que JavaScript no puede leer; hay límites de pedidos; las credenciales de los portales se guardan cifradas; los archivos subidos se validan por su contenido real y no sólo por su extensión.
- **Tareas programadas** en horario argentino, con un bloqueo que impide que dos instancias hagan el mismo trabajo a la vez.

---

## Cómo está pensado

### 1. El modelo redacta, el sistema verifica

Una instrucción en el prompt funciona casi siempre, y cuando falla no avisa. Por eso cada respuesta pasa por controles hechos en código antes de llegar al abogado.

```mermaid
sequenceDiagram
    actor Ab as Abogado
    participant C as Orquestador de Clara
    participant M as Modelo de lenguaje
    participant H as Herramientas
    participant V as Verificaciones

    Ab->>C: Consulta (+ documentos o causa fijada)
    C->>C: Arma el contexto: causa, documentos, criterios y modelos del estudio
    C->>M: Pedido con el contexto
    loop Mientras el modelo pida herramientas
        M->>C: Pide una herramienta
        C->>H: La ejecuta (y trae por su cuenta los datos que dependan de otra)
        H-->>C: Resultado
        C->>M: Devuelve el resultado
    end
    M-->>C: Borrador de respuesta
    C->>V: Verifica el borrador
    Note over V: Cada artículo citado se lee contra la ley<br/>Cada frase entre comillas, contra su fallo<br/>Se marcan las fechas que nadie aportó<br/>Se quita lo que diga «guardé» sin haberlo guardado
    V-->>C: Respuesta verificada
    C-->>Ab: Respuesta con fuentes enlazadas y documentos para abrir
```

El detalle de los controles sobre la jurisprudencia está en la nota técnica **Citas verificables**: el modelo sólo puede referirse a un fallo con un número, y es el código el que arma la cita real desde lo que la búsqueda efectivamente trajo.

### 2. Los datos del cliente se copian, no se generan

En el lote de demandas, la demanda se redacta una sola vez como matriz, con un casillero en lugar de cada dato. El modelo nunca ve los datos del cliente, así que no los puede reescribir.

```mermaid
flowchart LR
    P["Planilla del abogado"] --> R["Clara identifica cada columna<br/>y propone el lote"]
    R --> OK{"¿El abogado<br/>confirma?"}
    OK -- no --> R
    OK -- sí --> MAT["El modelo redacta UNA matriz<br/>con casilleros: {actor}, {monto}…"]
    MAT --> FILL["El sistema completa cada fila<br/>con sus datos, sin el modelo"]
    FILL --> CHK["Control por demanda:<br/>están todos sus datos · ninguno de otra fila<br/>· ningún casillero vacío · ninguna fila repetida"]
    CHK --> OUT["Hasta 8 demandas en Word"]
```

En una demanda individual rige lo mismo: los datos identificatorios se copian de lo que cargó el abogado, y lo que falta queda marcado para completar, nunca inventado.

### 3. Nunca afirmar la ausencia de algo que no se verificó

```mermaid
flowchart TB
    N["Cada noche: el sistema recorre la cartera<br/>del abogado en PJN y MEV"] --> NOV["Trae las novedades de<br/>los últimos días hábiles"]
    NOV --> LEE{"¿Pudo leer<br/>el despacho?"}
    LEE -- sí --> AN["Lee qué resolvió el juzgado y,<br/>si fija un plazo, cuántos días y desde cuándo"]
    AN --> PZ["Propone el plazo · el abogado lo confirma"]
    LEE -- no --> NL["La novedad entra igual,<br/>marcada «no se pudo leer»"]
    PZ --> MAIL["Correo de la mañana"]
    NL --> MAIL
    MAIL --> SEP["Lo leído y lo no leído van separados:<br/>nunca «sin plazo» sobre un despacho que no se leyó"]
```

Si un portal falla, el sistema avisa al equipo el mismo día.

### 4. Nada sale del estudio sin el abogado

Ninguna herramienta envía, emite ni agenda nada por su cuenta. Clara prepara el correo, la factura o la audiencia; el abogado revisa y confirma.

### 5. Un corpus que no deduce lo que la fuente no dice

- El tribunal, la fecha y la materia de cada fallo se leen de la publicación. Si la fuente no los informa, no se deducen.
- Cada norma se admite sólo si el conteo de artículos coincide en tres fuentes independientes.
- Los escritos del estudio se anonimizan antes de entrar, y se rechaza cualquier fragmento con identificadores personales.
- Cada carga es idempotente: correrla dos veces da el mismo resultado que correrla una.

### 6. Cobrar sólo lo confirmado

La suscripción se da de alta en MercadoPago sólo con un precio confirmado. Las notificaciones de pago se reciben con su firma verificada y se procesan en dos etapas; una reconciliación diaria compara el estado con MercadoPago, y el precio pactado se mantiene para cada cliente aunque cambie el de lista.

---

## Las 40 herramientas de Clara

Cada herramienta es una acción concreta del sistema que el modelo puede pedir; el sistema la ejecuta y le devuelve el resultado.

<details>
<summary>Ver la lista completa</summary>

**Ley y jurisprudencia**
1. Buscar normativa: el texto oficial de un artículo, o qué artículo regula un tema.
2. Buscar jurisprudencia: fallos reales del corpus.

**La causa y el estudio**
3. Buscar caso · 4. Registrar caso · 5. Editar caso
6. Consultar expediente: qué pasó en una causa sincronizada.
7. Escritos del expediente: lo que presentaron las partes y lo que resolvió el juzgado.
8. Importar expediente desde el portal.
9. Anotar en la causa · 10. Consultar la bitácora

**Plazos y agenda**
11. Calcular vencimiento, sin guardar nada.
12. Registrar vencimiento · 13. Consultar vencimientos
14. Preparar agenda: deja lista una audiencia o reunión para que el abogado la agende.

**Análisis y estrategia**
15. Analizar caso: admisibilidad, puntos en disputa y pasos previos antes de demandar.
16. Analizar novedad y sugerir escrito.
17. Analizar expediente y preparar escrito.

**Redacción**
18. Generar escrito (incluye carta documento) · 19. Editar escrito
20. Generar demanda
21. Preparar lote de demandas · 22. Generar lote de demandas
23. Generar contrato · 24. Generar oficio · 25. Generar testimonio
26. Confeccionar pieza ejecutiva · 27. Controlar título ejecutivo
28. Generar escrito de liquidación, con sus anexos.
29. Adjuntar anexo · 30. Guardar modelo del estudio

**Cálculos y planillas**
31. Calcular liquidación laboral
32. Calcular actualización «Barrios»
33. Actualizar capital laboral con tasa activa
34. Consultar planilla · 35. Preparar planilla

**Correo, Drive y facturación** (si el estudio conectó su cuenta de Google o habilitó la facturación)
36. Traer prueba del Drive · 37. Consultar la prueba del caso
38. Buscar en los correos del caso · 39. Preparar correo
40. Preparar factura C electrónica

</details>

---

## Stack

Java 17 · Spring Boot · PostgreSQL con búsqueda vectorial · React · TypeScript · Claude (Anthropic) · MercadoPago · ARCA

---

## Estado

**En producción:** Clara con sus 40 herramientas y sus verificaciones; el corpus de jurisprudencia y normativa; escritos, demandas, lote de demandas, contratos, oficios, testimonios y juicio ejecutivo; sincronización con PJN y MEV; plazos y avisos; liquidaciones previsionales y cálculos laborales; planes, cobro y prueba gratuita; registro abierto al público.

**Próximamente:** emisión de la factura electrónica (construida, en homologación); un segundo lote de normas nacionales que llevaría el total a 222; respuestas en streaming; recorrido guiado dentro de la aplicación; especialización de Clara según la práctica de cada estudio.

---

## Autor

**Luciano Barili**, abogado y desarrollador. Trece años de ejercicio en un estudio jurídico, de procurador a socio, y desarrollo de software desde 2022. Cofundador y desarrollador de IuraNovit.

[LinkedIn](https://www.linkedin.com/in/lucianobarili/) · [iuranovit.ar](https://iuranovit.ar)
