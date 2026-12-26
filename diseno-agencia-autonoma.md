# Diseño: agencia digital que opera sola

8 de diciembre de 2026 · Borrador para tu aprobación

---

## Resumen para ti (2 minutos)

**Qué es:** un negocio que vende páginas web a negocios de tu ciudad: taquerías, barberías, consultorios, talleres, etc. Un asistente de IA atiende por WhatsApp las 24 horas, arma la página y cobra. Tú solo apruebas desde tu celular lo que tiene que ver con dinero.

**Para qué:** generar ingresos sin que dejes tu vida normal, y juntar unos MXN 10,000 para lanzar después una tienda en línea manejada igual.

### Cómo funciona, paso a paso

1. Un anuncio en Facebook e Instagram invita a dueños de negocio a escribir por WhatsApp.
2. El asistente contesta (texto o notas de voz), entiende el negocio y en minutos le enseña una **página de muestra con su nombre**.
3. Arma una cotización y **te la manda a ti** por WhatsApp: `[Aprobar] [Editar] [Rechazar]`.
4. Si apruebas, le manda al cliente una liga de Mercado Pago por el 50 % de anticipo. El dinero cae directo en tu cuenta.
5. Con el anticipo pagado, termina la página con el logo y las fotos del cliente (hasta 2 rondas de cambios).
6. **Tú apruebas la entrega**, se publica la página y se cobra el otro 50 %.
7. Cada mes se cobra el mantenimiento.

### Lo que haces tú

- **Una sola vez (~1 día, te guío paso a paso):** abrir las cuentas a tu nombre (lista abajo).
- **Diario (10–30 min):** aprobar o rechazar desde tu WhatsApp.
- **Nunca:** escribirle a clientes, diseñar ni programar.

### Lo que siempre pasa por ti

Todo gasto (anuncios, planes, dominios), cada cotización, cada entrega, descuentos y devoluciones. **El sistema no tiene ninguna función para mover ni devolver dinero.**

### Cómo te enteras de lo que hago

- **Resumen diario a las 8 pm** (hora de Monterrey) por WhatsApp. Ejemplo:

  ```
  Resumen de hoy
  • 6 negocios escribieron; 2 vieron su página de muestra
  • 1 cotización aprobada: Barbería Don Beto, $2,900
  • Cobrado hoy: $1,450 (anticipo)
  • Pendiente tuyo: 1 entrega por aprobar
  • Anuncios: $70 gastados de $1,000 aprobados
  ```

- **Reporte semanal** en palabras sencillas: qué hice, por qué y qué propongo.
- **Bitácora:** cada acción queda anotada con su motivo, para que la revises cuando quieras.

### Cuánto cuesta arrancar (estimación)

| Concepto | Costo |
|---|---|
| Chip nuevo para el WhatsApp del negocio | MXN 100–150, una vez |
| Plataforma donde vive el sistema (Floot, ya conectada) | MXN 0 al inicio: plan gratis con USD 3 de saldo y 3,000 créditos de IA |
| WhatsApp Business de Meta | MXN 0 de cuota; según Meta, las primeras 1,000 respuestas al mes son gratis |
| Mercado Pago | Comisión por cada cobro (sale de lo cobrado) |
| Prueba de anuncios | MXN 1,000–1,500, solo si tú la apruebas |
| **Total** | **~MXN 1,100–1,650** |

Los costos vienen de la investigación del 5 de diciembre; los confirmo al configurar cada cuenta.

**Regla de paro:** si en 3 semanas de anuncios no hay ninguna venta, se paran y revisamos.

**Lo que no te prometo:** ingresos garantizados. **Lo que sí:** que cada peso que se gaste lo apruebas tú, y que vas a saber qué pasa y por qué.

---

## Qué necesito que abras a tu nombre (una sola vez)

1. **Chip nuevo.** Puede ir en tu mismo celular como segunda línea (si acepta 2 chips o eSIM) o en uno prestado: solo sirve para recibir el código de verificación. Hazle la recarga mínima para que la línea no se venza. Ese número queda manejado por el sistema y ya no se usa en la app de WhatsApp.
2. **Gmail nuevo** para el negocio.
3. **Tu WhatsApp de siempre:** ahí te llegan las aprobaciones. Solo le escribes una vez al número del negocio para activarlo.
4. **Página de Facebook e Instagram** del negocio, creadas con tu Facebook de siempre (Meta exige identidad real).
5. **WhatsApp Business Platform** en Meta, con el chip nuevo.
6. **Mercado Pago** (si no tienes) y sus llaves de conexión.
7. **Cuenta de anuncios de Meta** con tu tarjeta, cuando lancemos la prueba.
8. **Alta en el SAT (RESICO)** cuando entren los primeros cobros: sirve para facturar y para verificar el negocio en Meta.

Las llaves de conexión las pegas tú en el formulario seguro de la plataforma, nunca en el chat. Las contraseñas siempre son tuyas.

## Fases

| Fase | Qué pasa | Tu parte |
|---|---|---|
| 1. Semana 1 | Abres las cuentas; yo construyo todo y lo pruebo usando tu celular como cliente de prueba | Cuentas y probar |
| 2. Semana 2 | Lanzamos la prueba de anuncios | Aprobar el presupuesto |
| 3. Semanas 3–6 | Ajusto lo que no funcione; si vende, subimos los anuncios con las ganancias | Aprobar |
| 4. Con ~MXN 10,000 | Llamadas con voz de IA y la tienda en línea | Aprobar |

## Lo que el sistema nunca hace

- Escribir en frío a gente que no lo contactó. Meta bloquea el número y la ley lo restringe.
- Hacerse pasar por persona: se presenta como asistente virtual, y si el cliente quiere hablar con alguien, te pasa el caso.
- Mover, transferir o devolver dinero.
- Prometer resultados ("vas a vender el doble") o publicar reseñas falsas.
- Usar los datos de los clientes para otra cosa.

---

## Detalle técnico (para construir)

### Objetivos

- Primer cliente pagado en 4 semanas o menos desde que se lanzan los anuncios.
- El dueño dedica 30 min al día o menos.

**Fuera de la v1:** llamadas de voz, respuestas con voz, anuncios automáticos, facturación automática, tienda en línea y dominio propio por cliente.

**Lo que haría fracasar el proyecto aunque funcione:**
- que el dueño tenga que contestar clientes;
- que se gaste dinero sin su aprobación;
- que Meta banee el número;
- costos fijos de más de MXN 300 al mes antes de tener ventas;
- que la operación diaria consuma los créditos de Claude del dueño.

### Restricciones

- **Capital:** MXN 2,000 en total.
- **Leyes de México:**
  - Ley de Protección de Datos Personales: aviso de privacidad.
  - REPEP: nada de llamadas ni mensajes publicitarios que nadie pidió.
  - CFDI si un cliente pide factura.
- **Reglas de Meta:**
  - Cloud API oficial.
  - Solo se escribe a quien dio su permiso (opt-in).
  - Fuera de la ventana de 24 h, solo plantillas aprobadas.
  - Política de IA: el asistente atiende a los clientes del propio negocio, ofrece paso a una persona y no responde temas generales.
- **Créditos:**
  - Todo lo que corre 24/7 vive en Floot.
  - Claude entra una vez por semana (tarea programada) y cuando algo falla.

### Enfoques considerados

| Enfoque | A favor | En contra | Decisión |
|---|---|---|---|
| **Floot, una sola app** | Ya está conectado. Trae base de datos, endpoints, tareas programadas, IA y transcripción, y una plantilla de agente con aprobaciones. Tiene plan gratis para arrancar. | Plataforma joven. Faltan por confirmar los límites del plan gratis para publicar. | **Elegido** |
| ElevenLabs Agents + servidor aparte | Trae voz y WhatsApp de fábrica | Igual hace falta otro servidor para aprobaciones, cobros y páginas. Cuesta USD 6 o más al mes. | Para la fase 4 (voz) |
| Servidor propio en Cloudflare Workers | Casi gratis y robusto | Más trabajo para construirlo y mantenerlo (más créditos) y más cuentas para el dueño | Descartado |

### Componentes (una sola app en Floot)

1. **Sitio de la agencia**
   - Inicio, ejemplos por giro, precios, botón de WhatsApp, aviso de privacidad y términos.
   - Con SSR para que lo encuentren en Google.
2. **Páginas de clientes (todas en la misma app)**
   - Cada página es un registro en la tabla `sites`: slug, plantilla, contenido en JSON, fotos y estado (`muestra`, `pagada` o `publicada`).
   - Tres plantillas: comida, belleza/servicios y profesional/consultorio.
   - URL `/{slug}`.
   - Las muestras llevan marca de agua y `noindex` hasta que se paga el anticipo.
   - Tarjeta de vista previa (og:image) para cuando se comparte por WhatsApp.
3. **Asistente de WhatsApp** (scaffold `floot-agents` + `floot-agents-access-control`)
   - Endpoint GET para la verificación y endpoint POST para los eventos del webhook de Meta, con validación de la firma `X-Hub-Signature-256`.
   - Notas de voz: se descarga el audio y se transcribe con `floot-ai-transcribe`.
   - Herramientas del agente:
     - `ver_precios`
     - `mostrar_ejemplos`
     - `guardar_datos_negocio`
     - `crear_muestra`
     - `proponer_cotizacion`: crea una aprobación.
     - `enviar_liga_pago`: solo funciona si la cotización está aprobada.
     - `registrar_cambios`
     - `solicitar_entrega`: crea una aprobación.
     - `pasar_a_humano`: usa `ask_supervisor`.
   - Modelo para platicar: el más barato que pase las pruebas de calidad en español (candidato: `gpt-6-luna`). Un modelo más fuerte solo para redactar las páginas.
   - Meta de costo: menos de MXN 1 por conversación.
   - Se presenta como asistente virtual y solo habla de los servicios de la agencia.
4. **Aprobaciones por WhatsApp**, del número del negocio al WhatsApp personal del dueño
   - Gratis por la ventana de servicio de 24 h: cada mensaje o botón que toca el dueño la reinicia.
   - Mensajes interactivos con 3 botones: Aprobar, Editar y Rechazar.
   - "Editar" acepta texto libre ("bájale a 2,500") y el agente lo aplica.
   - Solo se aceptan órdenes del número del dueño (lista blanca).
   - Si la ventana está cerrada, los pendientes se guardan y se envían en cuanto el dueño escriba. Opcional: un aviso con plantilla *utility* (~MXN 0.17).
   - Si no hay respuesta, recordatorio a las 2 h (solo con la ventana abierta). **Nada se aprueba solo.**
5. **Cobros con Mercado Pago**
   - Ligas (Checkout Pro) para el anticipo, la liquidación y la mensualidad.
   - El webhook de notificaciones marca el pago y avisa al dueño.
   - El código no tiene funciones de reembolso ni de transferencia.
6. **Seguimientos** (`floot-agents-scheduling` / `queueTask`)
   - Dentro de la ventana de 24 h, sin restricción.
   - Después, solo con plantillas *utility* aprobadas y solo a quien ya pidió cotización.
   - Máximo 2 seguimientos por cliente.
7. **Panel del dueño:** app interna con inicio de sesión de Floot. Muestra a los clientes y su etapa (collections), las conversaciones, las páginas, los cobros y la bitácora.
8. **Bitácora** (tabla `events`)
   - Cada acción con fecha, quién la hizo (asistente, Claude o dueño), qué hizo y por qué, en lenguaje sencillo.
   - De aquí salen el resumen diario y el reporte semanal.
9. **Resumen diario:** tarea programada a las 20:00, hora de Monterrey (America/Monterrey), por WhatsApp. Si la ventana está cerrada, se envía en cuanto el dueño escriba.
10. **Revisión semanal de Claude:** tarea programada de Claude Code, los lunes.
    - Lee la bitácora y las conversaciones de la semana.
    - Corrige instrucciones y plantillas.
    - Prepara anuncios nuevos para que el dueño los apruebe.
    - Escribe el reporte semanal.

### Precios propuestos (los puedes cambiar)

- **Paquete Presencia: MXN 2,900**, 50 % de anticipo y 50 % al entregar. Incluye:
  - página de una sección;
  - botón de WhatsApp y mapa;
  - código QR para imprimir;
  - guía para dar de alta el negocio en Google Maps;
  - 3 meses de hospedaje.
- **Mantenimiento: MXN 399 al mes** a partir del mes 4: hospedaje y hasta 2 cambios al mes.
- **Extras (fase 2):** menú digital, citas en línea y dominio propio (el dominio lo paga el cliente).

Referencia de mercado: una landing hecha por un freelancer cuesta MXN 3,000–10,000 (GoDaddy México, nov 2025).

### Pruebas antes de lanzar

- Con el número de prueba de Meta y el celular del dueño como cliente, hacer 5 conversaciones completas:
  - texto;
  - nota de voz;
  - una cotización aprobada y otra rechazada;
  - un pago en modo de prueba;
  - una entrega.
- Comprobar que ningún camino manda una liga de pago sin aprobación.

### Decisiones que tomé yo (revísalas)

- **Floot** como plataforma.
- **WhatsApp para aprobar, gratis con la ventana de 24 h:** lo pediste así. Descarté Telegram, y también los programas no oficiales de GitHub (Baileys, whatsapp-web.js): van contra las reglas de WhatsApp, Meta banea esos números y necesitan una computadora prendida todo el día.
- **Mercado Pago para cobrar:** es lo más usado en México y acepta tarjeta, transferencia y OXXO.
- **Muestra gratis antes de cobrar.**
- **Páginas de clientes dentro de la misma app:** así no cuesta más cada cliente nuevo.
- **Claude revisa una vez por semana.**
- **Precio propuesto:** MXN 2,900 + MXN 399 al mes.

### Pendiente de ti

1. Ciudad: **Monterrey** (resuelto).
2. Qué ya tienes: ¿RFC? ¿Mercado Pago (o cuenta de Mercado Libre)? ¿Tu celular acepta 2 chips o eSIM?
3. Nombre del negocio: propuesta **Aparece MTY**, falta tu sí. El correo de Doti se guarda para la tienda en línea.

### Fuentes

- Meta, precios de WhatsApp Business Platform (dic 2026): developers.facebook.com/documentation/business-messaging/whatsapp/pricing
- Floot: plan y saldo consultados en tu cuenta el 8 dic 2026.
- Precios de mercado en México: GoDaddy México (nov 2025) y Cronoshare.
