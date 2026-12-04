---
name: indice
description: "Índice de los 63 formularios de Proceso civil: demandas, contestaciones, audiencia previa y vista — Escritos de trámite II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Proceso civil: demandas, contestaciones, audiencia previa y vista — Escritos de trámite II: índice de formularios

> Plugin `formularios-proceso-civil-tramite-2` · 63 formularios · normativa revisada el 25-11-2026.

## Qué es

Para el núcleo del pleito civil: demandas y contestaciones en el juicio ordinario y el verbal, reconvención, excepciones procesales, declinatoria, audiencia previa, vista y conclusiones. La prueba y los escritos de trámite tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-proceso-civil-tramite-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-proceso-civil`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-proceso-civil-tramite-1`: Escritos de trámite I
- `formularios-proceso-civil-comunicaciones-y-actas`: Comunicaciones y cartas y Actas, estatutos y escrituras

### Escritos de trámite y otros (63)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0868 | Incidente de nulidad de actuaciones por defecto de forma | `incidente-nulidad-actuaciones-defecto-forma-civ-0868` |
| CIV-0876 | Impugnación de la resolución que deniega la justicia gratuita, con reconocimiento excepcional | `impugnacion-resolucion-deniega-justicia-gratuita-civ-0876` |
| CIV-0879 | Escrito proponiendo la declinatoria por falta de jurisdicción debida a inmunidad de jurisdicción | `escrito-proponiendo-declinatoria-falta-jurisdiccion-civ-0879` |
| CIV-0890 | Escrito del demandante indicando el tribunal de remisión de los autos ante varios fueros electivos | `escrito-demandante-indicando-tribunal-remision-autos-civ-0890` |
| CIV-0901 | Otrosí de demanda pidiendo que el procurador practique los actos de comunicación | `otrosi-demanda-pidiendo-procurador-practique-actos-civ-0901` |
| CIV-0907 | Escrito que aporta una resolución dictada o notificada después del trámite de conclusiones | `escrito-aporta-resolucion-dictada-notificada-despues-civ-0907` |
| CIV-0913 | Minuta del procurador con derechos, gastos y suplidos | `minuta-procurador-derechos-gastos-suplidos-civ-0913` |
| CIV-0936 | Proposición de reproducción de palabra, sonido e imagen con medio instrumental | `proposicion-reproduccion-palabra-sonido-e-imagen-medio-civ-0936` |
| CIV-0947 | Petición oral de diligencias finales durante el trámite de conclusiones | `peticion-oral-diligencias-finales-durante-tramite-civ-0947` |
| CIV-0953 | Impugnación del informe elaborado por detective privado | `impugnacion-informe-elaborado-detective-privado-civ-0953` |
| CIV-0955 | Hechos y fundamentos de la contestación a la demanda ordinaria que opone defectos de capacidad | `hechos-fundamentos-contestacion-demanda-ordinaria-civ-0955` |
| CIV-0956 | Hechos y fundamentos de la contestación a la demanda ordinaria que opone defectos de representación | `hechos-fundamentos-contestacion-demanda-ordinaria-civ-0956` |
| CIV-0957 | Hechos y fundamentos de la contestación a la demanda ordinaria que opone litispendencia | `hechos-fundamentos-contestacion-demanda-ordinaria-civ-0957` |
| CIV-0958 | Hechos y fundamentos de la contestación ordinaria que se opone a la acumulación de acciones | `hechos-fundamentos-contestacion-ordinaria-opone-civ-0958` |
| CIV-0959 | Hechos y fundamentos de la contestación a la demanda ordinaria que opone defectos de la demanda | `hechos-fundamentos-contestacion-demanda-ordinaria-civ-0959` |
| CIV-0960 | Hechos y fundamentos de la contestación ordinaria que opone falta de litisconsorcio necesario | `hechos-fundamentos-contestacion-ordinaria-opone-falta-civ-0960` |
| CIV-0961 | Petición del demandado en la audiencia previa de que el juez revise de oficio su competencia | `peticion-demandado-audiencia-previa-juez-revise-oficio-civ-0961` |
| CIV-0962 | Intervención del actor que integra voluntariamente la litis en la audiencia previa, y resolución | `intervencion-actor-integra-voluntariamente-litis-civ-0962` |
| CIV-0965 | Planteamiento por el actor de la falta de representación del demandado en la audiencia previa | `planteamiento-actor-falta-representacion-demandado-civ-0965` |
| CIV-0966 | Hechos y fundamentos de la contestación ordinaria que opone inadecuación de procedimiento | `hechos-fundamentos-contestacion-ordinaria-opone-civ-0966` |
| CIV-0968 | Hechos y fundamentos de la contestación a la demanda ordinaria que opone cosa juzgada | `hechos-fundamentos-contestacion-demanda-ordinaria-civ-0968` |
| CIV-0973 | Intervención del demandante que añade una petición en la audiencia previa, con oposición y protesta | `intervencion-demandante-anade-peticion-audiencia-civ-0973` |
| CIV-0975 | Intervención en la audiencia previa sobre inadecuación de procedimiento por razón de la materia | `intervencion-audiencia-previa-sobre-inadecuacion-civ-0975` |
| CIV-0978 | Intervención en la audiencia previa sobre defectos de la demanda y aclaraciones | `intervencion-audiencia-previa-sobre-defectos-demanda-civ-0978` |
| CIV-0982 | Otrosí de la demanda de persona jurídica exenta que no aporta justificante de la tasa judicial | `otrosi-demanda-persona-juridica-exenta-no-aporta-civ-0982` |
| CIV-0984 | Otrosí de la demanda que fija la cuantía en la pretensión de condena a entregar un inmueble | `otrosi-demanda-fija-cuantia-pretension-condena-civ-0984` |
| CIV-0988 | Otrosí de la demanda que fija la cuantía en una reclamación de cantidad dineraria | `otrosi-demanda-fija-cuantia-reclamacion-cantidad-civ-0988` |
| CIV-1003 | Escrito que subsana defectos de la demanda en la determinación de la cuantía | `escrito-subsana-defectos-demanda-determinacion-cuantia-civ-1003` |
| CIV-1016 | Impugnación del reparto de la demanda con solicitud de nulidad y remisión al órgano competente | `impugnacion-reparto-demanda-solicitud-nulidad-remision-civ-1016` |
| CIV-1029 | Otrosí de la contestación que pide llamar a un tercero al juicio ordinario | `otrosi-contestacion-pide-llamar-tercero-juicio-civ-1029` |
| CIV-1031 | Escrito del demandante que identifica a un tercero para notificarle la pendencia del juicio verbal | `escrito-demandante-identifica-tercero-notificarle-civ-1031` |
| CIV-1033 | Otrosí del demandante que pide llamar a un tercero sin la condición de demandado | `otrosi-demandante-pide-llamar-tercero-sin-condicion-civ-1033` |
| CIV-1062 | Otrosí de la demanda de juicio verbal que anuncia el uso de abogado y procurador no preceptivos | `otrosi-demanda-juicio-verbal-anuncia-uso-abogado-civ-1062` |
| CIV-1063 | Procurador de su renuncia a la representación del poderdante (comunicación) | `procurador-renuncia-representacion-poderdante-civ-1063` |
| CIV-1066 | Manifestación del demandante de satisfacción extraprocesal del derecho de reparación civil | `manifestacion-demandante-satisfaccion-extraprocesal-civ-1066` |
| CIV-1068 | Personación y allanamiento total del demandado en juicio ordinario | `personacion-allanamiento-total-demandado-juicio-civ-1068` |
| CIV-1071 | Personación y allanamiento total del demandado en juicio verbal | `personacion-allanamiento-total-demandado-juicio-verbal-civ-1071` |
| CIV-1082 | Otrosí de demanda que pide emplazar al demandado domiciliado en el extranjero (Convenio de La Haya) | `otrosi-demanda-pide-emplazar-demandado-domiciliado-civ-1082` |
| CIV-1083 | Otrosí de la demanda que pide una medida urgente antes del reparto | `otrosi-demanda-pide-medida-urgente-antes-reparto-civ-1083` |
| CIV-1084 | Vista en segunda instancia con personación de procurador habilitado (solicitud) | `vista-segunda-instancia-personacion-procurador-civ-1084` |
| CIV-1090 | Escrito pidiendo copia de las grabaciones originales de la vista | `escrito-pidiendo-copia-grabaciones-originales-vista-civ-1090` |
| CIV-1092 | Escrito pidiendo suspender la vista por coincidencia de señalamientos del letrado | `escrito-pidiendo-suspender-vista-coincidencia-civ-1092` |
| CIV-1112 | Escrito del demandante que se opone a la nulidad de actuaciones por copia inexacta | `escrito-demandante-opone-nulidad-actuaciones-copia-civ-1112` |
| CIV-1120 | Escrito general de contestación a la demanda y oposición | `escrito-general-contestacion-demanda-oposicion-civ-1120` |
| CIV-1134 | Escrito general del demandante que contesta a la reconvención | `escrito-general-demandante-contesta-reconvencion-civ-1134` |
| CIV-1135 | Escrito general de contestación a la demanda con reconvención | `escrito-general-contestacion-demanda-reconvencion-civ-1135` |
| CIV-1143 | Escrito pidiendo que el juicio se celebre en dos meses desde la audiencia previa (art. 429.3 LEC) | `escrito-pidiendo-juicio-celebre-dos-meses-desde-civ-1143` |
| CIV-2698 | Escrito del demandado que pide suspender el verbal por prejudicialidad administrativo-laboral | `escrito-demandado-pide-suspender-verbal-civ-2698` |
| CIV-2704 | Escrito que contesta a la declinatoria de competencia internacional en juicio ordinario | `escrito-contesta-declinatoria-competencia-civ-2704` |
| CIV-2711 | Escrito del demandante que admite la falta de competencia territorial del tribunal | `escrito-demandante-admite-falta-competencia-civ-2711` |
| CIV-2714 | Personación de los herederos del demandante fallecido en el juicio de reclamación de paternidad | `personacion-herederos-demandante-fallecido-juicio-civ-2714` |
| CIV-2716 | Escrito del demandante que pide seguir el juicio de paternidad contra los herederos del demandado | `escrito-demandante-pide-seguir-juicio-paternidad-civ-2716` |
| CIV-2725 | Escrito del demandado que pide oír a una persona allegada en el proceso de medidas de apoyo | `escrito-demandado-pide-oir-persona-allegada-proceso-civ-2725` |
| CIV-2730 | Escrito del demandante que elige el tribunal competente tras declararse la incompetencia territorial | `escrito-demandante-elige-tribunal-competente-tras-civ-2730` |
| CIV-2731 | Petición de nuevo señalamiento de la vista por enfermedad del abogado | `peticion-nuevo-senalamiento-vista-enfermedad-abogado-civ-2731` |
| CIV-2732 | Petición de nuevo señalamiento de la vista por coincidir con otro señalamiento del abogado | `peticion-nuevo-senalamiento-vista-coincidir-otro-civ-2732` |
| CIV-2733 | Escrito del demandante que defiende la competencia territorial del tribunal | `escrito-demandante-defiende-competencia-territorial-civ-2733` |
| CIV-2734 | Escrito del demandante que subsana la falta de certificación del matrimonio antes de la admisión | `escrito-demandante-subsana-falta-certificacion-civ-2734` |
| CIV-2736 | Petición del actor para ampliar la demanda a nuevos demandados antes de la contestación | `peticion-actor-ampliar-demanda-nuevos-demandados-antes-civ-2736` |
| CIV-2738 | Petición del demandado para acumular dos juicios ordinarios por el mismo accidente de tráfico | `peticion-demandado-acumular-dos-juicios-ordinarios-civ-2738` |
| CIV-2765 | Escrito general de contestación a la demanda con posibles excepciones procesales | `escrito-general-contestacion-demanda-posibles-civ-2765` |
| CIV-2766 | Escrito del perjudicado ya indemnizado que renuncia a las acciones ejercitadas en la demanda | `escrito-perjudicado-ya-indemnizado-renuncia-acciones-civ-2766` |
| CIV-2771 | Escrito que pide el emplazamiento por edictos del demandado de domicilio desconocido | `escrito-pide-emplazamiento-edictos-demandado-domicilio-civ-2771` |
