# Bre-B como base para herramientas de cobro recurrente / cobranza para micronegocios colombianos (estado a dic-2026)

> Nota metodológica: en esta sesión WebFetch estaba bloqueado (banrep.gov.co, ambitojuridico.com, cobre.com y firux.co no resolvieron). Todo lo de abajo viene de resúmenes de búsqueda web, no de leer las páginas completas. Muchas fuentes son blogs de comparación o de marketing de terceros (Firux, Tiendy, Mentora, etc.), y en algunos casos son proveedores que venden el mismo producto. Las cifras que no salen del Banco de la República, el DANE ni de medios grandes (Forbes, Valora Analitik, El Tiempo, Portafolio) deben tomarse como indicativas. Hay que verificar todo contra banrep.gov.co antes de publicarlo.

## 1. Bre-B: hechos técnicos y regulatorios, adopción y hoja de ruta

### Takeaway
Bre-B tiene adopción masiva: ~36 M usuarios, ~1.700–1.800 M transacciones y ~$262–264 billones en su primer año (oct-2025 a oct-2026). Pero es sobre todo P2P: solo ~4,9 % de las llaves son de personas jurídicas. Hoy la norma vigente solo cubre P2P y P2B. Recaudos, pagos empresariales y nómina están en proyecto de regulación (publicado el 2-oct-2026), con reglas esperadas a finales de 2026 y uso en 2027. Los pagos recurrentes y el request-to-pay nativos todavía no están regulados de forma integral. Un tercero sin licencia no puede ser participante: entra por un banco o por un agregador/participante indirecto (ej. Cobre vía Credibanco).

### Cited Findings
**Adopción**
- Primer año (oct-2026): más de 36 millones de usuarios y más de 1.700 millones de transacciones, según el BanRep (resumen de búsqueda de la nota "Bre-B cumple un año") — [BanRep](https://www.banrep.gov.co/es/noticias/bre-b-cumple-un-anio-en-colombia); [Latambyte](https://latambyte.com/notas/bre-b-el-sistema-de-pagos-inmediatos-de-colombia-sumo-1-700-millones-de-transacciones-en-su/)
- Cifras que no cuadran entre fuentes: Forbes reporta ~1.800 M transacciones por $262,6 billones; otra fuente da ~1.796 M por ~$264 billones y ~10 M de operaciones diarias — [Forbes Colombia](https://forbes.co/economia-y-finanzas/bre-b-gana-terreno-frente-al-efectivo-y-prepara-su-salto-a-pagos-empresariales); [Yahoo/La República vía búsqueda](https://es-us.noticias.yahoo.com/bre-b-dispara-comercios-llaves-155232130.html)
- 116 millones de llaves registradas. El 62 % de las operaciones fue menor a $50.000 (otra nota dice 65 %) — [Latambyte](https://latambyte.com/notas/bre-b-el-sistema-de-pagos-inmediatos-de-colombia-sumo-1-700-millones-de-transacciones-en-su/)
- Según ANIF, las transacciones mensuales pasaron de ~65 M (oct-2025) a ~230 M (sep-2026) — citado en [PymeNoticias](https://www.pymenoticias.com/post/bre-b-primer-ano-pagos-inmediatos-comercios) y [Think TIC](https://thinktic.co/blog/2026/10/21/bre-b-un-ano-como-cobrar-pymes-colombia-2027/)
- Las entidades conectadas pasaron de 128 (6-oct-2025) a 245 (30-sep-2026) — [Think TIC](https://thinktic.co/blog/2026/10/21/bre-b-un-ano-como-cobrar-pymes-colombia-2027/)
- Según Colombia Fintech, solo el 4,9 % de las llaves corresponde a personas jurídicas. El comercio es el principal reto — [El Diario](https://www.eldiario.com.co/noticias/economia/bre-b-entra-en-una-nueva-etapa-piden-que-el-estado-y-los-comercios-impulsen-su-expansion/)
- Solo datos de Bold, no del sistema: los comercios activaron 74.935 llaves nuevas entre jun y ago-2026 (+77 %) e hicieron 53,5 M de transacciones por ~$3,2 billones. Comida y bebidas concentró 54,7 % — [Yahoo Noticias](https://es-us.noticias.yahoo.com/bre-b-dispara-comercios-llaves-155232130.html)
- No encontré un desglose oficial P2P vs P2B. El documento técnico del BanRep (feb-2026) separa transferencias entre personas, pero el fragmento recuperado no da la proporción — [BanRep documento técnico feb-2026](https://www.banrep.gov.co/sites/default/files/publicaciones/archivos/documento-tecnico-bre-b-febrero-2026.pdf)

**Reglas y límites**
- Tope por transacción de 1.000 UVB, unos $12,11 M COP en 2026 (Resolución 3488 del 31-dic-2025) — [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/); [SmartGadgets](https://www.smartgadgets.com.co/blogs/noticias/boton-bre-b-pagar-en-una-tienda-colombia). Fuentes secundarias; falta verificar en BanRep.
- El BanRep fijó tarifa cero entre entidades durante tres años, pero cada entidad decide qué cobra a su cliente — [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/). No lo pude confirmar en una fuente primaria; una búsqueda dirigida no lo encontró.
- Las transferencias entre personas naturales han sido gratuitas hasta ahora, pero la regulación permite que cada entidad fije tarifas — [Forbes Colombia](https://forbes.co/economia-y-finanzas/bre-b-gana-terreno-frente-al-efectivo-y-prepara-su-salto-a-pagos-empresariales)
- El marco vigente solo contempla P2P y P2B. P2B significa pagos en comercio con QR estático o dinámico estandarizado — [Forbes Colombia](https://forbes.co/2026/09/21/economia-y-finanzas/breb-empresarial/); [BanRep "Conozca Bre-B"](https://www.banrep.gov.co/es/bre-b/que-es)
- En marzo de 2026 el BanRep actualizó la regulación para exigir más transparencia sobre fallas y notificaciones — [Vanguardia](https://www.vanguardia.com/colombia/2026/07/22/colombia-avanza-hacia-los-pagos-automaticos-bre-b-habilitara-debitos-recurrentes-sin-tarjetas/)

**Hoja de ruta**
- PR-DSP-007 (proyecto del 7-jul-2026) propone añadir pagos a personas jurídicas y la referencia de pago — [Mascolombia](https://mascolombia.com/banco-de-la-republica-bre-b-nomina-recaudos-regulacion-2027-primer-ano/)
- El 2-oct-2026 el BanRep publicó para comentarios un paquete que habilita pagos entre empresas, recaudos, pagos a proveedores, nómina y pagos del Gobierno. La regulación quedaría definida a fin de 2026 y estaría disponible para usuarios en 2027 — [Valora Analitik](https://www.valoraanalitik.com/regulacion-para-pagos-de-nomina-y-recaudos-por-bre-b-quedaria-habilitada-desde-finales-de-2026/); [Forbes Colombia](https://forbes.co/2026/09/21/economia-y-finanzas/breb-empresarial/)
- Según análisis, el proyecto "facilita recaudos, pero no regula integralmente la nómina ni los pagos recurrentes" — [Mascolombia](https://mascolombia.com/banco-de-la-republica-bre-b-nomina-recaudos-regulacion-2027-primer-ano/)
- Ámbito Jurídico (resumen de búsqueda): la orden de pago solo se entiende dada cuando el ordenante autoriza, con autenticación fuerte, una solicitud preparada por el beneficiario o un iniciador. Puede autorizarse por anticipado para pagos recurrentes. El proyecto no trata los pagos recurrentes de manera integral — [Ámbito Jurídico](https://www.ambitojuridico.com/noticias/comercial/analisis-esta-listo-bre-b-para-las-finanzas-abiertas-todavia-no)
- Según Firux, la directora de Sistemas de Pago del BanRep (Ana María Prieto) habló de una norma de débitos automáticos a fines de 2026 y uso en 2027 — [Firux](https://firux.co/blog/debito-automatico-bre-b) (fuente secundaria y comercial)
- Los débitos automáticos con llaves Bre-B están en la hoja de ruta del BanRep — [La FM](https://www.lafm.com.co/economia/bre-b-podra-ser-utilizado-para-debitos-automaticos-398216); [Portafolio](https://www.portafolio.co/economia/finanzas/debitos-automaticos-con-llaves-bre-b-como-funcionaran-y-que-pagos-podra-programar-para-evitar-dolores-de-cabeza-493271); [El Tiempo](https://www.eltiempo.com/economia/finanzas-personales/debitos-automaticos-con-bre-b-asi-funcionaran-los-pagos-recurrentes-sin-tarjetas-en-colombia-3553078)
- Hay un borrador (citado como PR-DSP-008, oct-2026) que plantea QR obligatorio, llave de comercio y referencia de pago. No es norma definitiva — resumen de búsqueda sobre [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/) y [Firux](https://firux.co/blog/datafono-o-qr-bre-b-costos). Ninguna fuente de prensa confirmó ese código.
- Las fuentes no coinciden sobre cuándo las personas naturales podrán generar su propio QR: una dice el 1S-2026 y otra el 2S-2026 — [Firux](https://firux.co/blog/que-es-bre-b-cobrar-con-qr); [Mentora](https://mentoracolombia.com/bre-b-para-negocios-colombia-2026-cobrar-sin-comisiones/)

**Quién puede integrarse**
- Cobre es el "primer participante indirecto" certificado en Bre-B. Se conecta a través de Credibanco como nodo y opera como agregador: sus llaves son de cuentas agregadoras — [LatamFintech](https://www.latamfintech.co/articles/cobre-fintech-de-pagos-empresariales-sera-el-primer-participante-indirecto-en-habilitar-pagos-desde-bre-b-en-colombia); [El Tiempo](https://www.eltiempo.com/amp/mas-contenido/cobre-permitira-que-negocios-reciban-pagos-de-sus-clientes-desde-bre-b-3492953); [Portafolio](https://blogs.portafolio.co/negocios-e-inspiracion/cobre-sera-participante-en-bre-b-y-sello-acuerdo-con-cabify/)
- En el modelo agregador, quien paga ve el nombre del agregador y no el del comercio — [Ámbito Jurídico (vía búsqueda)](https://www.ambitojuridico.com/noticias/comercial/analisis-esta-listo-bre-b-para-las-finanzas-abiertas-todavia-no)
- Ámbito Jurídico critica que el Anexo 8 de la reglamentación propuesta trae al perímetro a adquirentes no vigilados y agregadores, pero los hace depender de los canales y tarifas de un banco, sin coordinación con la SFC — [Ámbito Jurídico](https://www.ambitojuridico.com/noticias/comercial/analisis-esta-listo-bre-b-para-las-finanzas-abiertas-todavia-no)
- Lista oficial de participantes — [BanRep FAQ participantes](https://www.banrep.gov.co/es/bre-b/preguntas-frecuentes/participantes)

**Finanzas abiertas**
- El Decreto 0368 de 2026 crea finanzas abiertas obligatorias. Los participantes son vigiladas por la SFC y personas jurídicas no vigiladas que se vinculen por un capítulo específico. La inscripción en un directorio es el requisito central — [Normograma Colpensiones](https://normativa.colpensiones.gov.co/compilacion/docs/decreto_0368_2026.htm); [Deloitte](https://www.deloitte.com/latam/es/services/legal/perspectives/co-16abril2026-boletin-legal-corporativo.html); [Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=275576)
- El decreto prohíbe el trato discriminatorio a terceros no vigilados que cumplan requisitos y obliga a las vigiladas a publicar sus criterios de vinculación — [Insurtech Colombia](https://insurtechcolombia.com/boletin-regulatorio-aic-decreto-0368-de-2026-una-lectura-completa-del-open-finance-obligatorio/)
- La SFC tiene hasta 12 meses para fijar los requisitos del directorio. Según Ámbito Jurídico, el Decreto 1489 de 2026 le dio seis meses adicionales para el cronograma — [Normograma](https://normativa.colpensiones.gov.co/compilacion/docs/decreto_0368_2026.htm); [Ámbito Jurídico](https://www.ambitojuridico.com/noticias/comercial/analisis-esta-listo-bre-b-para-las-finanzas-abiertas-todavia-no)

### Inferences
- Una startup sin licencia no puede conectarse directo a Bre-B (el sistema de pagos de bajo valor del BanRep). Las vías reales son tres: (a) que el micronegocio use su propia llave o QR de banco o billetera, y la startup solo orqueste cobros, recordatorios y conciliación; (b) integrarse vía API con un agregador o participante indirecto (Cobre, Wompi, Bold, DRUO, etc.), que custodia los fondos; (c) a futuro, registrarse como tercero no vigilado en el directorio de finanzas abiertas (Decreto 0368/2026), algo improbable antes de 2027–2028 por los plazos de la SFC.
- La ventana real del "cobro recurrente nativo Bre-B" (débito autorizado, referencia de pago, recaudo) se abre en 2027. Hoy un SaaS solo puede hacer QR/llave + recordatorio + conciliación manual o vía agregador.
- Que solo ~4,9 % de las llaves sean de personas jurídicas sugiere que buena parte de los micronegocios cobra con llaves personales (celular, cédula). Eso hace atractiva la conciliación sobre cuentas personales, pero también la dificulta: no hay referencia de pago ni webhook.

### Gaps
- No pude leer el texto del Decreto 1692 de 2020, cuyo marco de sistemas de pago de bajo valor se compiló en el Decreto 2555/2010 (esto es conocimiento previo, sin verificar en esta sesión). Tampoco las circulares del BanRep (DSP/CRE) ni el estándar QR EMVCo del BanRep. Falta verificar en banrep.gov.co.
- No confirmé el estado de la Circular Externa 004 de 2024 de la SFC, ni cómo se relaciona el Decreto 1297 de 2022 con el Decreto 0368 de 2026. Las fuentes encontradas tratan el 0368 como el marco de open finance obligatorio.
- No hay un % oficial P2P vs P2B, ni el número de comercios con llave en todo el sistema.
- La "tarifa cero por tres años" no está confirmada en una fuente primaria.

## 2. Proveedores con API para recibir y confirmar pagos Bre-B, precios, y confirmación sin licencia

### Takeaway
Varios PSP y agregadores ya ofrecen Bre-B por API o QR: Cobre (participante indirecto, foco B2B y checkout), Wompi (QR al 1 %), Bold (QR físico 0 %, QR Pro 1,5 % + IVA), DRUO (débitos recurrentes con llave Bre-B, el primero en hacerlo), y PayU, PlacetoPay y Kushki en activación o beta. Nequi Negocios, Daviplata y el plan básico de Bancolombia cobran 0 %, pero sin API pública documentada. Una startup sin licencia puede confirmar pagos automáticamente solo si el dinero pasa por la cuenta de un agregador con webhooks. Si el dinero llega a la llave del propio comerciante, hoy no hay un mecanismo regulado (finanzas abiertas aún sin directorio operativo).

### Cited Findings
- Cobre permite habilitar Bre-B en el checkout de la empresa, propio o el de Cobre, y lo usa para dispersar nómina y desembolsar créditos en tiempo real — [Cobre blog](https://www.cobre.com/es-co/blog/aumenta-tus-ventas-habilitando-bre-b-en-tu-checkout-con-cobre); [Forbes](https://forbes.co/economia-y-finanzas/esta-pasarela-esta-usando-bre-b-para-dispersar-nominas-y-desembolsar-creditos-en-tiempo-real); [Cobre "cómo funciona Bre-B para empresas"](https://www.cobre.com/es-co/blog/como-funciona-bre-b-para-empresas). No encontré precios públicos.
- DRUO es, según la prensa, la primera fintech en habilitar débitos automáticos con llaves Bre-B (matrículas, suscripciones, cuotas de administración). Funciona con una autorización inicial y cobros posteriores automáticos — [Vanguardia, 22-jul-2026](https://www.vanguardia.com/colombia/2026/07/22/colombia-avanza-hacia-los-pagos-automaticos-bre-b-habilitara-debitos-recurrentes-sin-tarjetas/); [El Espectador](https://www.elespectador.com/economia/finanzas-personales/como-habilitar-debitos-automaticos-con-llave-bre-b-para-pagos-mensuales-noticias-hoy/); [Territorio Bitcoin](https://www.territoriobitcoin.com/colombia-acelera-los-pagos-desde-cuentas-bancarias-y-abre-una-nueva-batalla-por-los-cobros-recurrentes/)
- Rebill prepara débitos desde cuentas bancarias, pero no ha comunicado que vaya a usar Bre-B — [Territorio Bitcoin](https://www.territoriobitcoin.com/colombia-acelera-los-pagos-desde-cuentas-bancarias-y-abre-una-nueva-batalla-por-los-cobros-recurrentes/)
- Wompi: 2,65 % + $700 + IVA por transacción y 1 % para QR. Hay versiones contradictorias sobre si su Bre-B en checkout está activo o "en proceso" — [Mentora](https://mentoracolombia.com/pasarelas-de-pago-colombia-2026-comisiones-wompi-bold-mercadopago/); [andres-dev](https://andres-dev.com/wompi-la-nueva-pasarela-de-pagos-de-bancolombia/); [bran-d](https://bran-d.com.co/blog/pasarelas-de-pago-colombia-wompi-bold-mercadopago-epayco-2026)
- Bold: link de pago a 2,99 % + $900 (3,59 % + $900 con abono inmediato), QR físico Bre-B al 0 % y QR Pro al 1,5 % + IVA. No publica una función de cobro recurrente — [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/); [digitaltrendy360](https://digitaltrendy360.com.co/link-de-pago/)
- Mercado Pago: link de pago a 3,29 % + $800 + IVA (al instante) o 2,79 % + $800 (a 14 días), sin mensualidad — [btodigital](https://btodigital.com/pasarelas-pago-colombia-comparativa-guia-negocio/); [estante.store](https://estante.store/herramientas/calculadora-comision-mercadopago-colombia)
- Nequi Negocios, DaviPlata y el plan básico de Bancolombia son gratis para recibir Bre-B — [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/)
- PayU y PlacetoPay tienen QR Bre-B en activación; Kushki tiene Bre-B en beta — [onepay](https://www.onepay.la/pasarelas-de-pago-colombia); [lastopdelatam](https://lastopdelatam.com/co/pasarelas-de-pago/mejores-pasarelas-de-pago-colombia) (secundarias)
- Para suscripciones con tarjeta se recomiendan PayU o Wompi con tokenización. También aparecen Chebre (pagos recurrentes), Kushki, Nuvei y ePayco — [comparativas 2026, p.ej. btodigital](https://btodigital.com/pasarelas-pago-colombia-comparativa-guia-negocio/)
- Firux cita una tarifa de 1 % + IVA por venta confirmada, con mínimo de $500 + IVA (aparentemente su propio servicio de confirmación por QR) — [Firux](https://firux.co/blog/datafono-o-qr-bre-b-costos)
- "Bre-B para empresas" (breb.app) se presenta como una API que soporta cobros únicos o recurrentes con control de monto por cuota. No pude verificar quién la opera ni su licencia — [breb.app](https://breb.app/)

### Inferences
- Modelo viable sin licencia: un SaaS de orquestación que se conecta por API a un agregador (Cobre, Wompi, DRUO, Bold). El agregador recibe los fondos, emite el webhook y liquida al comercio. El SaaS cobra suscripción o un fee encima. El riesgo es que el agregador lance el mismo producto (DRUO ya hace recurrentes).
- Modelo "llave propia + conciliación": el comerciante recibe gratis en Nequi o Daviplata, y el SaaS solo recuerda y concilia. Para confirmar automáticamente necesitaría leer notificaciones o extractos, por ejemplo parseando correos o SMS de confirmación, comprobantes enviados por WhatsApp con OCR, o exportes CSV. Es frágil, y raspar la banca en línea con credenciales tiene riesgo legal y de términos de uso. No encontré fuentes sobre su legalidad.
- La referencia de pago (PR-DSP-007/008) sería clave para la conciliación automática. Si llega en 2027, baja mucho la barrera para conciliar sin ser PSP.

### Gaps
- No hay precios públicos de Cobre, DRUO ni Nequi Negocios para su API.
- No sé si Nequi o Daviplata exponen webhooks o APIs a terceros para comercios pequeños.
- No pude verificar Truora, Treinta ni ePayco en relación con Bre-B.

## 3. Competidores colombianos en cobro recurrente y cobranza para pequeños negocios

### Takeaway
El espacio ya tiene varios jugadores: OnePay (WhatsApp + Bre-B + suscripciones + cobranza con IA), Elocuenti (cobranza por WhatsApp sobre Wompi), MiCobro (cuentas de cobro con QR Bre-B para independientes, freemium), Treinta (libreta de fiados con recordatorios automáticos), DRUO (débito recurrente) y software vertical para colegios (Quid, CertiEdu, Wepago, CODI EDU, AGIL). No encontré cifras de tracción de ninguno, y casi ninguno publica precios.

### Cited Findings
- OnePay ofrece cobro por WhatsApp, Bre-B, cobranza con IA y suscripciones con débito automático. Dice que los cobros por WhatsApp tienen 98 % de apertura frente a 20 % del correo (cifra del propio proveedor) — [OnePay](https://www.onepay.la/); [OnePay WhatsApp](https://onepay.la/productos/whatsapp); [OnePay links](https://onepay.la/productos/links-de-pago)
- Elocuenti hace recordatorios y cobro en la misma conversación de WhatsApp (tarjeta, PSE, Nequi, QR, Bre-B) sobre Wompi. No publica tarifas — [Elocuenti](https://www.elocuenti.com/whatsapp-collections)
- MiCobro genera cuentas de cobro con QR Bre-B y recordatorios por WhatsApp para independientes. El plan gratis permite 3 cuentas de cobro al mes, y los recordatorios automáticos figuran como "Próximamente" — [MiCobro](https://micobro.co/)
- Treinta lleva el control de deudas o fiados por cliente y permite recordatorios de pago automáticos — [Treinta funcionalidades](https://treinta.co/funcionalidades/); [Treinta](https://treinta.co/)
- Quid cobra desde $2.000 por estudiante al año e integra con Siigo, Alegra o Loggro solo en el plan Convenio — [Quid](https://quid.pw/)
- CertiEdu maneja pensiones y cobra vía Wompi; no publica precio — [CertiEdu](https://certiedu.com.co/soluciones/finanzas/pensiones/index.html)
- Wepago para colegios: sin mensualidad, pagos por PSE, Nequi, Bancolombia o tarjeta, conciliados por estudiante — [Wepago](https://wepago.com/sectores/instituciones-educativas)
- CODI EDU y AGIL Cartera Colegios ofrecen facturación de pensiones y cartera, sin precio público — [CODI EDU](https://codi.com.co/edu); [AGIL](https://agilcolombia.com/cartera-colegios/)
- Otros contenidos que compiten por el mismo nicho: [Vorify](https://vorify.com.co/intelligence/bre-b-para-negocios), [Firux](https://firux.co/blog/que-es-bre-b-cobrar-con-qr)

### Inferences
- El "cobro por WhatsApp + Bre-B" ya está tomado por varios jugadores pequeños (OnePay, Elocuenti, MiCobro, Firux). El diferenciador tendría que ser vertical (ligas, academias, arriendos) o de distribución, no de tecnología.
- En colegios hay saturación de software de cartera. Los nichos menos atendidos parecen ser ligas, academias de música o deporte, tutores y arrendadores pequeños. No encontré herramientas específicas para ellos, lo cual es evidencia de ausencia en búsqueda, no prueba de que no existan.

### Gaps
- No encontré información sobre Alegra o Siigo con cobro Bre-B, ni sobre Cobru, Mono, Payvalida o Tributi en este caso de uso.
- No hay cifras de clientes, ingresos o financiación de OnePay, Elocuenti, MiCobro ni DRUO.

## 4. Comparables internacionales

### Takeaway
En Brasil, Pix Automático (lanzado en 2025) creció rápido pero sigue siendo marginal (~0,14 % del Pix de personas en sep-2026). Asaas muestra que un modelo de cobranza para pymes con fee fijo por cobro (~R$ 1–2) escala: >240 mil empresas, ingresos de R$ 119 M en 2022. InfinitePay regala Pix y monetiza con tarjeta y crédito. En India, UPI AutoPay es masivo (~1.800 M de e-mandates en jul-2026) y Khatabook creció regalando recordatorios. CoDi/DiMo en México muestra que un rail de bancos centrales sin UX homogénea ni casos de uso se estanca.

### Cited Findings
- Pix Automático: los recebedores pasaron de ~1 mil (fin de 2025) a ~14 mil (2026); las transacciones, de 599 mil (dic-2025) a 8,92 M (sep-2026), ~0,137 % del Pix de personas físicas — [Finsiders](https://finsidersbrasil.com.br/pagamentos/pix/bc-ve-maior-adocao-do-pix-automatico-nos-proximos-meses/); [inss.net (datos abiertos BCB, fuente secundaria)](https://inss.net/pix-automatico-o-que-e-como-funciona-e-como-cancelar)
- Pix Automático supera R$ 1,2 mil millones por mes al cumplir un año — [Let's Money](https://www.letsmoney.com.br/noticias/pix-automatico-1-ano-1-bilhao-mes/); otra fuente da 9,5 M de operaciones y R$ 3,5 mil millones en 2T-2026 — [Seu Crédito Digital](https://seucreditodigital.com.br/pix-automatico-movimenta-r-35-bi/)
- Es obligatorio para las instituciones que ya operaban débito automático — [Tecnospeed](https://blog.tecnospeed.com.br/pix-por-aproximacao-pix-automatico/); [Fenacon](https://fenacon.org.br/noticias/pix-automatico-torna-se-obrigatorio-e-promete-facilitar-a-vida-dos-microempreendedores-individuais/)
- Asaas: más de 240 mil empresas según su web (2026), frente a 166 mil o 118 mil clientes activos en 2023. Ingresos de R$ 118,9 M en 2022 y R$ 48,7 M en 2021. La cobranza es su principal fuente de ingreso — [Asaas materiais](https://materiais.asaas.com/cobranca-recorrente); [Exame](https://exame.com/negocios/empresa-que-usa-tecnologia-para-cobrar-contas-que-voce-tem-a-receber-asaas-levanta-r-50-milhoes/); [Money Report](https://www.moneyreport.com.br/negocios/exame-ele-fatura-r-217-mi-antecipando-pagamentos/)
- Asaas cobra ~R$ 1,59–2,15 por Pix o boleto recibido (dic-2026, aparentemente con A/B testing) y R$ 0,79–1,08 los primeros tres meses — [nacao.digital](https://nacao.digital/blog/taxas-asaas/); [abacatepay](https://www.abacatepay.com/blog/taxas-do-asaas)
- InfinitePay: Pix gratis; tarjeta de crédito al 4,20 % en una cuota. Fue la institución de mayor crecimiento de llaves Pix (~3,5 M, dato de hace ~2,5 años) — [InfinitePay Pix](https://www.infinitepay.io/pix); [paymentreview](https://paymentreview.com/reviews/infinitepay/)
- UPI: ~1.800 M de transacciones e-mandate en los 10 bancos principales en jul-2026, frente a 585 M un año antes. AutoPay está excluido del MDR propuesto. El RBI unificó el marco de e-mandates el 21-abr-2026. Los mandatos se pueden portar entre apps (OC-223) — [fastfee](https://fastfee.in/blog/upi-autopay-emi-collection-mdr-2026); [medianama](https://www.medianama.com/2026/08/223-npci-upi-autopay-interoperability/); [paymentsecuritypros](https://paymentsecuritypros.com/rbi-e-mandate-framework-2026/) (secundarias)
- Khatabook: recordatorios por WhatsApp o SMS gratis, ~10 M MAU (dato de 2021, reportado por la empresa), crecimiento orgánico. Luego intentó monetizar con crédito — [Inc42](https://inc42.com/startups/sequoia-surge-backed-khatabook-is-helping-indian-shopkeepers-get-cashback/); [PYMNTS 2021](https://www.pymnts.com/news/b2b-payments/2021/indias-smbs-replace-paper-khata-ledgers-with-digitized-khatabooks/)
- CoDi/DiMo: DiMo llegó a 16,4 M usuarios registrados pero solo 3,1 M de operaciones en 2025. CoDi promediaba ~12 mil operaciones diarias en dic-2023. Las causas: desconocimiento, preferencia por SPEI y UX distinta entre bancos. Banxico respondió homologando la UX (reglas de jun-2026) y con 86 entidades públicas cobrando vía CoDi — [El Financiero](https://www.elfinanciero.com.mx/economia/2025/11/13/iniciativas-de-banxico-para-promover-pagos-digitales-avanzan-leeento-usuarios-no-conocen-codi-y-dimo/); [Conexión Cumplimiento](https://conexioncumplimiento.com/el-reto-de-jubilar-el-efectivo-codi-y-dimo-crecen-de-forma-sostenida-pero-banxico-busca-simplificar-su-uso/); [Mobile Time](https://mobiletime.la/noticias/18/06/2026/mexico-transferencias-moviles/); [Fortuna y Poder](https://fortunaypoder.com/economia/el-fracaso-de-codi-la-mayoria-de-la-gente-en-la-calle-todavia-no-sabe-ni-que-es)

### Inferences
- Bre-B se parece más a Pix y UPI (adopción P2P masiva) que a CoDi. Aun así, el recurrente nativo tarda: Pix Automático sigue marginal un año después de su lanzamiento.
- Patrones que funcionaron afuera: (1) el recordatorio gratis como loop viral, porque cada recordatorio expone la marca al deudor (Khatabook); (2) un fee fijo pequeño por cobro conciliado en lugar de un %, como Asaas con ~R$ 2; (3) monetizar luego con crédito o adelanto sobre los cobros (Asaas, Khatabook), lo que en Colombia exige capital o licencia.
- Asaas e InfinitePay son instituciones de pago licenciadas. Ningún comparable exitoso grande opera sin licencia o sin un partner que custodie fondos.

### Gaps
- No encontré precios actuales de Razorpay Subscriptions, ni datos de Cora, Paytm Soundbox o de apps de "Pix cobrança" sin licencia.

## 5. Tamaño del mercado objetivo

### Takeaway
DANE EMICRON 2024: ~5,3 M micronegocios, 90,5 % de cuenta propia (~4,8 M), con ventas de $191,2 billones. El efectivo es casi universal (98,5 %). No encontré el % que vende a crédito o cobra mensualmente, ni el % con RUT o Cámara de Comercio.

### Cited Findings
- 5.297.252 micronegocios en 2024, con ventas de $191,2 billones; 90,5 % de los propietarios son cuenta propia y 9,5 % empleadores — [DANE boletín EMICRON 2024](https://www.dane.gov.co/files/operaciones/EMICRON/bol-EMICRON-2024.pdf); [presentación](https://www.dane.gov.co/files/operaciones/EMICRON/pres-EMICRON-2024.pdf)
- 2.321.469 micronegocios en las 24 ciudades principales — [DANE](https://www.dane.gov.co/files/operaciones/EMICRON/bol-Departamentos-EMICRON-2024.pdf)
- El 98,5 % de los micronegocios recibe efectivo. En vendedores ambulantes, el pago por transferencia o internet subió a 19,4 % en 2024 (11,2 % en 2023) — [DANE presentación 2024](https://www.dane.gov.co/files/operaciones/EMICRON/pres-EMICRON-2024.pdf); [DANE ambulantes](https://www.dane.gov.co/files/operaciones/EMICRON/bol-EMICRONVendedoresAmbulantes-2024.pdf)
- Ya existe EMICRON 2025 (24 ciudades) — [DANE](https://www.dane.gov.co/files/operaciones/EMICRON/pres-EMICRON-24Ciudades-2025.pdf). No extraje cifras.
- Caracterización de unidades de baja escala (Banca de las Oportunidades, ago-2026) — [BdO](https://www.bancadelasoportunidades.gov.co/sites/default/files/2026-08/caracterizacion-de-las-unidades-economicas-de-baja-escala.pdf). No extraje cifras.

### Inferences
- El segmento con cobro mensual (academias, gimnasios pequeños, tutores, arrendadores, ligas, colegios pequeños) es una fracción de los 5,3 M y está sobre todo en servicios. Estimarlo requiere microdatos de EMICRON por CIIU. Un SAM razonable sería de cientos de miles, no millones, pero esto es una inferencia sin dato.

### Gaps
- No encontré el % que vende a crédito o fía, el % que cobra mensualidades, el % con RUT, ni el número de independientes que facturan con cuenta de cobro.

## 6. Riesgos

### Takeaway
Los riesgos principales son cuatro: (1) dependencia de bancos o agregadores, que controlan los fondos, las tarifas y los webhooks, y que pueden lanzar el mismo producto (DRUO ya tiene débito recurrente con llave); (2) herramientas gratuitas (Nequi Negocios, Daviplata, Bancolombia 0 %, QR Bold 0 %, Treinta con recordatorios); (3) incertidumbre regulatoria y de calendario (recaudos y recurrentes en 2027); (4) baja disposición a pagar de micronegocios que viven en efectivo.

### Cited Findings
- Los terceros no vigilados dependen de canales y tarifas de un banco en la reglamentación propuesta — [Ámbito Jurídico](https://www.ambitojuridico.com/noticias/comercial/analisis-esta-listo-bre-b-para-las-finanzas-abiertas-todavia-no)
- Recibir Bre-B es gratis en Nequi Negocios, DaviPlata y Bancolombia básico, y el QR físico de Bold cobra 0 % — [Tiendy](https://www.tiendycolombia.com/blog/bre-b-para-negocios/)
- Las entidades pueden empezar a cobrar tarifas en el futuro — [Forbes](https://forbes.co/economia-y-finanzas/bre-b-gana-terreno-frente-al-efectivo-y-prepara-su-salto-a-pagos-empresariales); [Vorify](https://vorify.com.co/intelligence/bre-b-para-negocios)
- Contradicción sobre retenciones: a oct-2026 los pagos Bre-B no tienen retención especial y la retención del 1,5 % con tarjeta sigue vigente según una fuente; otra dice que se eliminó el 1-mar-2026 — [resumen de búsqueda, Tiendy/Firux](https://firux.co/blog/bre-b-y-la-dian)
- La DIAN y el reporte de pagos Bre-B preocupan a la informalidad — [Firux](https://firux.co/blog/bre-b-y-la-dian)

### Inferences
- Viabilidad para un solo fundador sin licencia ni capital: posible como SaaS vertical delgado (recordatorios por WhatsApp + QR o llave del propio comercio + conciliación asistida + agenda de mensualidades), monetizado con suscripción baja (~$20–50 mil COP al mes; inferencia, sin dato de disposición a pagar). También se puede operar encima de un agregador con API. No es viable como procesador de pagos.
- El riesgo de "feature, no producto" es alto: bancos, Bold, Treinta y DRUO pueden añadir recordatorios recurrentes. La defensa sería verticalizar (ligas, academias, arriendos) y apalancar la distribución por WhatsApp (efecto viral tipo Khatabook).
- Momento: preparar el producto en 2026–2027 y enganchar la referencia de pago y el débito recurrente nativo cuando el BanRep los habilite en 2027.

### Gaps
- No hay datos de disposición a pagar de micronegocios colombianos por software de cobro, ni de churn o precio de Treinta o MiCobro.
