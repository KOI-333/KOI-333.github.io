# B2B SaaS en Colombia (dic-2026): (A) Software para propiedad horizontal y (B) Facturación electrónica DIAN para micro/independientes

> Method note: research done 12-dic-2026 via web search. Direct page fetches were blocked for several hosts (portafolio.co, descubre.vc, vivienda.com.co), so many findings rely on search-result snippets of the cited pages rather than full reads. Figures should be spot-checked before being used as hard numbers. Items without a source are listed under Gaps or flagged as background knowledge.

## A1. Market size: copropiedades, unidades, administradores, cuotas, morosidad

### Takeaway
There is no official national count of copropiedades or administradores in Colombia. The best 2026 anchor is Fedelonjas: about 6.7 million urban homes (47.88% of the urban stock) are under propiedad horizontal (PH). Software penetration is low (a Portafolio piece cites about 5% of buildings using specialized software), and morosidad in administration fees is a chronic, widely reported pain point, but nobody publishes reliable national figures for it.

### Cited Findings
- Fedelonjas (presented June 2026, Bogotá): ~6.7 million urban homes are under PH, i.e. 47.88% of urban homes — [vivienda.com.co](https://vivienda.com.co/propiedad-horizontal-colombia-arriendo-renta-corta/) (snippet via search; page fetch blocked)
- A 2025 bill to reform Ley 675 says the phenomenon still has to be quantified before it can be regulated, which confirms there is no consolidated count. It proposes a "Registro Único Nacional de Copropiedades y Administradores" (a proposal, not yet in force) — [Gaceta del Congreso 2063 de 2025](https://sidn.ramajudicial.gov.co/SIDN/PUBLICACIONES%20PERIODICAS/TEXTO%20COMPLETO%20Y%20TABLAS%20DE%20CONTENIDO/GACETA%20DEL%20CONGRESO/GACETA%20DEL%20CONGRESO%202025/GC%202063%20DE%202025.PDF); [Congreso Visible PL 14659](https://apicongresovisible.uniandes.edu.co/uploads/proyecto-ley/14659/1235/25.pdf)
- No single public authority supervises administradores. Oversight sits with the Asamblea General and the Revisor Fiscal, so there is no official count of administradores — [same Gaceta / search synthesis](https://sidn.ramajudicial.gov.co/SIDN/PUBLICACIONES%20PERIODICAS/TEXTO%20COMPLETO%20Y%20TABLAS%20DE%20CONTENIDO/GACETA%20DEL%20CONGRESO/GACETA%20DEL%20CONGRESO%202025/GC%202063%20DE%202025.PDF); [La República: "Administradores de propiedades horizontales tienen nueva norma"](https://www.larepublica.co/empresas/administradores-de-propiedades-horizontales-tienen-nueva-norma-2720054)
- ComunidadFeliz (2025) says Colombia has "three times more condominiums than Chile" — [Portal Innova](https://portalinnova.cl/?p=170348); [Diario Estrategia](https://www.diarioestrategia.cl/texto-diario/mostrar/5399789/comunidadfeliz-invierte-us3-millones-expandir-operacion-colombia)
- About 5% of copropiedades have specialized software for their building (older Portafolio article, year not confirmed) — [Portafolio: "Lanzan servicio low cost para el mercado de propiedad horizontal"](https://www.portafolio.co/innovacion/lanzan-servicio-low-cost-para-el-mercado-de-propiedad-horizontal-557950)
- Portafolio, on the shift from Excel to software in building and conjunto administration (fetch blocked) — [Portafolio 500909](https://www.portafolio.co/tecnologia/adios-a-las-cuentas-en-excel-asi-cambia-la-tecnologia-la-administracion-de-edificios-y-conjuntos-en-colombia-500909)
- Morosidad (undated, citing Edifito): more than half of residents in high-estrato conjuntos are not up to date on fees. In estratos 3–6, about 40% of overdue cartera is "mora fluctuante" (residents who catch up some months). One administrator estimates morosidad reaches 80% in estratos 1–2 — [Portafolio: "Morosos en conjuntos residenciales también es problema en estrato alto"](https://www.portafolio.co/economia/morosos-en-conjuntos-residenciales-tambien-es-problema-en-estrato-alto-533378)
- July 2026: overdue cartera "has become one of the main financial risks" for conjuntos and buildings, with a focus on how it is recorded in the financial statements (NIIF) — [Noticias RCN](https://www.noticiasrcn.com/economia/este-es-el-error-que-puede-alterar-los-estados-financieros-de-los-conjuntos-atento-1039303); see also [El Colombiano: "Cartera en mora pone a prueba a administradores"](https://www.elcolombiano.com/negocios/cartera-en-mora-pone-a-prueba-a-administradores-OK10381539) and [Valora Analitik: conjuntos podrían enfrentar serio riesgo en sus finanzas](https://www.valoraanalitik.com/?p=594739)
- Caution: the El Tiempo headline "cartera vencida… cae 16%" covers the whole financial system (-16.4% real annual to Dec-2025, total cartera COP 763 billones, Superfinanciera), not conjuntos — [El Tiempo](https://www.eltiempo.com/economia/finanzas-personales/cartera-vencida-en-cuotas-de-administracion-cae-16-pero-hogares-siguen-bajo-presion-financiera-3538849)
- Successive fines for mora cannot exceed the value of two monthly administration fees (Ley 675) — [El Tiempo](https://www.eltiempo.com/datos/esta-en-mora-con-la-cuota-de-administracion-de-su-apartamento-esto-es-todo-lo-que-debe-saber-3540105)
- There is a public "Liquidador PH" (Ley 675 interest-on-arrears calculator) from Gerencie, a sign of demand for cartera tools — [Gerencie](https://www.gerencie.com/ph/)
- A 2005-era press figure: legal loopholes in PH cost the fisco COP 200,000 million a year (old, context only) — [vLex/El Tiempo](https://vlex.com.co/vid/vacios-propiedad-horizontal-fisco-897417908)

### Inferences
- Rough sizing, my own estimate: 6.7M PH homes ÷ an assumed 50–150 units per copropiedad (mix of small buildings and large conjuntos) gives roughly 45k–130k copropiedades. ComunidadFeliz's "3x Chile" is consistent with a figure in the high tens of thousands. This is an estimate and needs validation.
- At about COP 800–1,500 per unit per month (see pricing below), SaaS revenue potential is COP 5–10 billion per month (about USD 1.3–2.5M per month) if fully penetrated. The larger prize is payments and recaudo of administration fees, which run to trillions of COP per year, and cartera recovery.
- With about 5% penetration, the market is greenfield. The bottleneck is distribution, because a professional administrador handles several copropiedades.

### Gaps
- No official count of copropiedades or administradores. Candidate sources: Fedelonjas, Cámara de Comercio (copropiedades register their legal personhood with alcaldías, not cámaras), alcaldía registers (Bogotá, Medellín), Superintendencia de Notariado y Registro.
- No reliable national average cuota de administración. Rough, unsourced background: Bogotá estrato 3–4 often pays COP 150k–400k per month.
- No national 2026 morosidad percentage for conjuntos.

## A2. Legal drivers of software demand (Ley 675, virtual assemblies, rendición de cuentas, electronic invoicing, 2025–2026 reforms)

### Takeaway
The demand drivers are Ley 675/2001 (assemblies, presupuesto, cuotas, mora interest, sanctions, rendición de cuentas), virtual and mixed assemblies (art. 42 Ley 675, eased by Decreto 398/2020, background), NIIF accounting, and possibly electronic invoicing of fees. In 2025–2026 several bills to reform Ley 675 are moving through Congress, centered on transparency, rendición de cuentas, a national register of administradores, and due process for sanctions. If passed, they would create direct compliance demand for software.

### Cited Findings
- PL 067/2025 Cámara (accumulated with PL 146/2025 Cámara) "modifies provisions of Ley 675 de 2001 … fortalecimiento del régimen de PH". A positive first-debate ponencia appeared in the Gaceta of 30-oct-2025 — [Congreso Visible](https://apicongresovisible.uniandes.edu.co/uploads/proyecto-ley/14659/629/26.pdf); [vLex: informe de ponencia positiva](https://vlex.com.co/vid/informe-ponencia-positiva-primer-1085254928)
- PL 031/2026 Senado (filed 21-jul-2026) adjusts due process for sanctions, rendición de cuentas, and executive collection of PH obligations. It proposes that administrations cannot automatically fine owners for missing assemblies — [El País Cali](https://www.elpais.com.co/colombia/multas-en-conjuntos-residenciales-cambiarian-con-proyecto-de-ley-esto-es-lo-que-propone-3020.html); [Blu Radio](https://www.bluradio.com/economia/bolsillo/proyecto-de-ley-le-quita-peso-a-residentes-de-conjuntos-no-habria-multas-por-faltar-a-las-asambleas-so35)
- PL 057/2026 Cámara (filed 20-jul-2026) strengthens transparency, rendición de cuentas, accountability and control in PH — [Gaceta 1347/2026 (redjurista)](https://www.redjurista.com/Compilaciones2018/gacetasCongreso/2026/gc_1347_2026.pdf); [Gaceta 0900/2026](https://www.redjurista.com/Compilaciones2018/gacetasCongreso/2026/gc_0900_2026.pdf)
- A bill to protect residents in assemblies (23-jul-2026) — [Asuntos Legales](https://www.asuntoslegales.com.co/actualidad/proyecto-de-ley-busca-proteger-a-residentes-en-las-asambleas-de-copropietarios-4442075)
- Nov-2026: Congress is discussing a bill to reform Ley 675 — [Occidente.co](https://occidente.co/?p=344949)
- A separate Blu Radio piece says "se cae el proyecto, la Ley 675 no será modificada". It is undated and may refer to an earlier bill — [Blu Radio](https://www.bluradio.com/economia/bolsillo/residentes-de-conjuntos-no-deben-pedirle-cacao-a-copropietarios-dejarian-que-negocio-continue-so35)
- A reform also proposes changes for pets in conjuntos (Valora Analitik via Pulzo) — [Pulzo](https://www.pulzo.com/nacion/personas-con-mascotas-conjuntos-tendrian-cambio-propiedad-horizontal-PP5267490A)
- Earlier reform attempts in 2022–2024 (PL 12768, 11120) did not pass, so the pattern is recurring — [Congreso Visible 12768](https://apicongresovisible.uniandes.edu.co/uploads/proyecto-ley/12768/1142/23.pdf); [Congreso Visible 11120](https://apicongresovisible.uniandes.edu.co/uploads/proyecto-ley/11120/681/22.pdf)

### Inferences
- Even if no reform passes, the bills signal political pressure for transparency, auditable records, and digital rendición de cuentas. A "compliance-ready" positioning (digital votes and quorum, immutable minutes, rendición de cuentas portal) is a credible wedge.
- If the "Registro Único de Administradores" passes, it would professionalize administradores and create a natural B2B channel.

### Gaps
- I did not verify with a primary source whether PH (as a non-profit legal entity) must issue electronic invoices for administration fees. Background understanding: residential PH is generally not a VAT/income taxpayer for fees, but it must issue electronic invoices for commercial income (parqueaderos, salones) and is required to receive and issue documento soporte and nómina electrónica for its employees. This must be confirmed with DIAN doctrine.
- Ley 2079/2021 (vivienda y hábitat) impact on PH not verified.
- Decreto 398/2020 (virtual assemblies) text not fetched; cited from background knowledge only.

## A3. Competitors in Colombia: pricing and traction

### Takeaway
The market is fragmented, with many local tools at COP 80k–500k per month per copropiedad or about COP 800 per unit per month. Funded entry: ComunidadFeliz (Chile) is investing USD 3M to enter Colombia, targeting 5,000 communities by the end of 2026. No dominant player is evident.

### Cited Findings
- **ComunidadFeliz (Chile):** USD 3M investment to expand in Colombia (2025). Goal is 5,000 communities by the end of 2026 — [Portal Innova](https://portalinnova.cl/?p=170348); [Descubre.vc](https://www.descubre.vc/noticia/comunidad-feliz-invierte-usd-3-millones-para-digitalizar-propiedad-horizontal-en-colombia-2025-07-07); [Xataka Colombia](https://www.xataka.com.co/aplicaciones/buenas-noticias-para-residentes-conjuntos-residenciales-colombia-esta-plataforma-internacional-llega-para-facilitar-administracion-digitalizar-propiedad-horizontal-pais). Colombian pricing not found.
- **Kondo:** Lite plan COP 150,000 per month (IVA incluido), COP 142,500 with discount. Plus plan COP 270,000 per month (COP 243,000 with discount). Custom plans for large conjuntos — [kondo.com.co](https://kondo.com.co/)
- **Resia:** free up to 50 units. Starter COP 800 per unit per month, up to 200 units — [resia.cloud/planes](https://resia.cloud/planes); [resia.cloud](https://resia.cloud/software-propiedad-horizontal-colombia)
- **VeciiApp:** annual plans from COP 850,000 per year, by number of units. Integrated citofonía from COP 1,580,000 per year — [veciiapp.com](https://www.veciiapp.com/)
- **Hoomee:** Básico from COP 79,000 per month, 6 months free trial — [hoomee.io](https://www.hoomee.io/)
- **Portea:** from COP 2,737,000 per year IVA incluido, no lock-in — [portea.com.co](https://www.portea.com.co/administrar-propiedad-horizontal/)
- **World Office (PH version, desktop accounting):** annual renewal from COP 204,000 without add-ons — [worldoffice.com.co](https://worldoffice.com.co/planesEscritorio.html)
- **SIPHO (a vendor comparison, interested party):** market range COP 90,000–500,000 per month depending on size and modules. Many vendors charge separately for contabilidad, citofonía and asamblea — [sipho.com.co](https://sipho.com.co/mejores-software-propiedad-horizontal-colombia)
- **Propiedata:** listed on G2 as "Software Líder para la Gestión de PH en LatAm". No pricing or traction found — [G2](https://www.g2.com/products/propiedata/discuss)
- A Colombian startup launched a PH resident app (Aug-2025) — [Vanguardia](https://www.vanguardia.com/economia/nacional/2025/08/04/startup-colombiana-lanza-app-que-revoluciona-la-vida-en-propiedad-horizontal/)
- Assembly app (2021) — [El Heraldo](https://www.elheraldo.co/tecnologia/2021/06/04/crean-app-para-que-asambleas-de-propietarios-dejen-de-ser-un-dolor-de-cabeza-822915/)
- Other references: [Portafolio: "Un aliado en procesos de PH"](https://www.portafolio.co/negocios/empresas/un-aliado-en-procesos-de-propiedad-horizontal-524282); Bancolombia publishes PH content (cartera letter templates, administrator change), so banks are also courting the segment — [Bancolombia blog](https://blog.bancolombia.com/negocios/modelo-de-carta-de-cobro-prejuridico-propiedad-horizontal/)

### Inferences
- Price anchor: about COP 80k–300k per month for a small or medium copropiedad (USD 20–75), or about COP 800 per unit per month. ARPA is low, so a solo founder needs either volume through administradores (multi-copropiedad accounts) or monetization of payments and recaudo.
- Gaps a solo founder could exploit: (1) a WhatsApp-native resident channel (cuenta de cobro, pago, PQRS, voting) instead of yet another app; (2) cartera and cobro automation (mora interest per Ley 675 caps, prejurídico letters, payment agreements); (3) compliant virtual assemblies with quorum by coeficiente and auto-generated actas, sold per event; (4) a tool for administradores who manage 5–20 small buildings, where most tools price per copropiedad.
- ComunidadFeliz's funded entry will raise awareness but also raise competition and CAC.

### Gaps
- Pricing and traction for Propiedata, Simón, Tu Conjunto, Mi Conjunto, Contapyme PH, Siigo PH, and Comuna were not found (search returned no data).
- No data on the number of copropiedades each player serves in Colombia.

## A4. International comparables and network effects

### Takeaway
The comparables show the PH model grows from SaaS into payments, ads, and services marketplaces. Mygate (India) gets 65–70% of revenue from ads because communities resist paying for software. TownSq claims more than 6M residents. Superlógica (Brazil) has more than 12k active condominiums and backing from Warburg Pincus. ComunidadFeliz leads in Chile.

### Cited Findings
- **TownSq (Brazil/US):** founded in 2013 as SocialCondo in Porto Alegre. Acquired by HOAM Ventures in 2022. Claims more than 6 million residents in 2,000 cities across the US, Brazil, Canada and Mexico — [GlobeNewswire 2022](https://www.globenewswire.com/news-release/2022/04/28/2431778/0/en/Private-Investment-Firm-HOAM-Ventures-Adds-TownSq-To-Fast-Growing-PropTech-Portfolio.html); [Baguete](https://www.baguete.com.br/noticias/hoam-ventures-compra-townsq)
- **Superlógica (Brazil):** first round from Warburg Pincus after 17 years in condo software. Warburg later reinforced its investment (R$150M). More than 12,000 active condominiums. Craft lists USD 63.5M total funding (unverified) — [Startups.com.br](https://startups.com.br/negocios/warburg-pincus-injeta-r-150-milhoes-na-superlogica/); [Craft](https://craft.co/superlogica-tecnologias); [Crunchbase](https://www.crunchbase.com/organization/superlogica). Do not confuse it with "Superlogic", a US loyalty company.
- **Mygate (India):** FY25 operating revenue Rs 173.5 crore (+80%), with one source saying Rs 186.6 crore (about USD 22.4M). Net loss Rs 15.4 crore (-61%). Ads are 65–70% of income because of "customer reluctance to pay for software". Raised INR 225 crore (about USD 24M) from Dharana Capital in 2025. Total funding is about USD 80–103M depending on source. Expects 25–30% FY26 growth — [Inc42](https://inc42.com/buzz/mygate-trims-fy25-loss-by-61-to-%E2%82%B915-4-cr/); [Inc42 ad model](https://inc42.com/startups/how-mygate-reduced-cash-burn-by-85-in-fy24-turned-ad-sales-into-biggest-revenue-generator); [Entrepreneur India](https://india.entrepreneur.com/business-news/mygate-bags-inr-225-crore-from-dharana-capital); [Wikipedia](https://en.wikipedia.org/wiki/MyGate)
- **NoBrokerHood (NoBroker):** offered its society app for free, which pressures Mygate pricing. The two companies filed data-theft lawsuits against each other in 2020 — [Wikipedia MyGate](https://en.wikipedia.org/wiki/MyGate)
- **ComunidadFeliz (Chile):** described as the leading condominium administration platform in Chile — [Portal Innova](https://portalinnova.cl/?p=170348)

### Inferences
- Network effects are mostly local (within one copropiedad) plus a two-sided marketplace: residents ↔ service providers (cleaning, repairs, insurance, delivery, ads). Cross-copropiedad network effects are weak. Administradores are the real multiplier, since one admin brings 5–30 buildings.
- Mygate's lesson: residents won't pay, and buildings pay little. Monetization comes from payments float/fees, brand ads, and services. In Colombia that points to payments via PSE, Bre-B (the instant-payments system from Banco de la República), and Nequi, plus a services marketplace.

### Gaps
- ComunidadFeliz user and funding totals and Chile pricing not retrieved.
- Mygate user counts (households) not retrieved.

## B1. Who is obligated, rules, penalties, and the DIAN free tool

### Takeaway
By 2026 the e-invoicing transition is effectively complete: virtually every formalized activity invoices electronically, the paper POS ticket has been replaced by the electronic equivalent document (DEE POS), and the rules are consolidated in Resolución Única DIAN 000227 de 2025. There were 1.27M enabled e-invoicers as of Sep-2024. DIAN's free tool carries only about 1% of daily volume. Enforcement is real: establishment closures and fines of 1% of unbilled operations.

### Cited Findings
- Res. 000165/2023 was modified by Res. 000202/2025 and compiled in Resolución Única DIAN 000227 of 23-sep-2025 — [Alegra blog](https://blog.alegra.com/colombia/facturacion-electronica-en-colombia/); [Res. 0202/2025 PDF](https://globbal.co/wp-content/uploads/2025/04/114-Res-DIAN-0202-2025-Actualizacion-Res-facturacion-Res-0165.pdf)
- Res. 000008 (31-jan-2024) modified Res. 000165. Annex 1.9 has been in force since 1-may-2024 — [Siempre al Día](https://siemprealdia.co/colombia/impuestos/sistema-de-facturacion-electronica-en-colombia/)
- In 2026 "prácticamente cualquier actividad económica formalizada factura electrónicamente". The transition calendar is over — [Highteck guide](https://highteck.com.co/facturacion-electronica-dian-2026-guia/); [Alegra pymes 2026](https://blog.alegra.com/colombia/como-deben-facturar-las-pymes-en-colombia/)
- The electronic POS document (DEE POS) replaces the paper POS ticket. The physical ticket is allowed only during technological failures. Sources conflict on whether the deadlines were all in 2024 or were rescheduled — [Alegra POS](https://blog.alegra.com/colombia/pos-electronico/)
- Res. DIAN 0011 de 2026 exists (content not reviewed) — [Cancillería normograma](https://cancilleria.gov.co/normograma/compilacion/docs/resolucion_dian_0011_2026.htm)
- 1,266,729 taxpayers enabled to e-invoice and 3,609 million electronic documents issued YTD (as of 1-sep-2024) — [DIAN consolidado cifras SFE](https://micrositios.dian.gov.co/sistema-de-facturacion-electronica/consolidado-cifras-sfe/); [Actualícese (early 2024: 1,143,000 facturadores)](https://actualicese.com/dian-presento-resultados-de-facturacion-electronica-van-1-143-000-facturadores-en-el-pais/)
- More than 32M electronic documents per day: about 84% sent via proveedores tecnológicos, about 15% via own software, and about 1% via the DIAN free service (date unclear) — [La República](https://www.larepublica.co/economia/dian-advirtio-sobre-una-serie-de-inconsistencias-en-emision-de-facturacion-electronica-4020502)
- The DIAN free service includes a free digital signature certificate (1-year validity), a fully virtual process, "Software Gratuito" operation mode, and enablement via tests — [DIAN Facturación gratuita](https://www.dian.gov.co/impuestos/factura-electronica/facturacion-gratuita/Paginas/default.aspx); [DIAN 5 pasos](https://www.dian.gov.co/Prensa/Paginas/NG-5-pasos-para-empezar-a-facturar-electronicamente-con-el-Servicio-Gratuito-de-Facturacion-Electronica-de-la-DIAN.aspx); [DIAN guía de uso](https://micrositios.dian.gov.co/sistema-de-facturacion-electronica/guia-de-facturacion-gratuita-dian)
- DIAN offered free invoicing to micro and small businesses — [La República](https://www.larepublica.co/economia/dian-ofrece-facturacion-gratuita-a-micro-y-pequenas-empresas-2744681)
- Penalties: closure of the establishment for up to 3 days, or an alternative fine (sources disagree: 5% vs 10% of the prior month's income). The fine for not invoicing is 1% of unbilled operations, capped at 950 UVT (art. 652-1 E.T.); invoicing without the requirements is penalized under art. 652 — [Actualícese sanciones](https://actualicese.com/sanciones-tributarias-aplicables-a-la-facturacion-electronica/); [Gerencie](https://www.gerencie.com/sanciones-por-facturacion.html); [INCP 2025](https://incp.org.co/publicaciones/2025/09/cierre-de-establecimientos-comerciales-por-no-expedir-factura-electronica/)
- Enforcement: more than 1,450 business closures for not e-invoicing (El Tiempo). DIAN visited more than 27,000 establishments (2024) and more than 8,000 shops for low e-invoice rotation. Fines for refusing to issue an e-invoice can reach COP 47.3M — [El Tiempo](https://www.eltiempo.com/economia/sectores/van-mas-de-1-450-cierres-de-empresas-por-no-facturar-de-manera-electronica-como-evitar-sanciones-para-su-negocio-3476190); [Cambio](https://cambiocolombia.com/empresas/articulo/2024/11/esta-al-dia-con-su-negocio-la-dian-visitara-mas-de-27000-establecimientos-por); [Actualícese](https://actualicese.com/dian-visito-mas-de-8-mil-comercios-por-baja-rotacion-en-factura-electronica/); [Asuntos Legales](https://www.asuntoslegales.com.co/consumidor/multas-por-negarse-a-entregar-factura-electronica-pueden-ser-de-hasta-47-3-millones-4251160)
- Conditions for whether a business must issue electronic invoices — [La República](https://www.larepublica.co/economia/estas-son-las-condiciones-para-saber-si-un-negocio-debe-emitir-facturacion-electronica-3893658)

### Inferences
- With about 1% of volume on the free DIAN tool, nearly all small obligated businesses already pay a provider or use bundled software. The free tool's UX (certificate, tests, web-only) is a known friction, but it sets a COP 0 price floor.
- The closure and fine enforcement wave is the demand driver for the still-informal and newly-formalizing segment. That is the gap: rotation-based audits push micro-merchants who issue few invoices.

### Gaps
- No official 2026 count of enabled facturadores. DIAN's consolidado page has 2026 cuts, but the total was not visible in snippets.
- Obligation details for documento soporte (purchases from non-obligated suppliers) and nómina electrónica in 2026, the Régimen Simple specifics, and the natural-person thresholds (background: personas naturales above 3,500 UVT of income, or regime SIMPLE) were not verified with primary sources in this pass.
- Limitations of the DIAN free tool (document caps, no inventory, no POS integration) were not confirmed from an official source.

## B2. Competitors, pricing, saturation, and a WhatsApp-invoicing gap

### Takeaway
The space is very crowded. Alegra starts at COP 17,900 per month and Siigo at about COP 9,992 per month (COP 119,900 per year for 24 documents). Siigo has offered WhatsApp invoicing since May 2025, and DIAN offers a free tool. There are dozens of proveedores tecnológicos (Facturatech even franchises). A pure WhatsApp invoicer is no longer a novel gap. Any remaining gap lies in vertical bundles (invoicing + cobro/pagos + documento soporte + nómina for 1–3 employees) for very low-volume users, or embedded in another workflow (e.g. PH).

### Cited Findings
- **Alegra (official pricing):** Facturación Emprendedor COP 17,900 per month (COP 13,425 per month annual). Contabilidad Emprendedor COP 74,900 per month. POS Emprendedor COP 25,900 per month. Nómina Emprendedor COP 29,900 per month (1–10 employees) — [alegra.com/colombia/precios](https://www.alegra.com/colombia/precios/)
- **Siigo (third-party):** e-invoicing from COP 9,992 per month (COP 119,900 per year) for 24 electronic documents per year and 1 user. Siigo Nube Emprendedor about COP 191k per month; another source cites COP 146k per month. Alegra's cheapest annual plan is COP 674,100 vs Siigo Nube's COP 1,751,920 — [programascontabilidad.com](https://programascontabilidad.com/comparativas-de-software/precios-de-software-contable-colombia-2026/); [Alegra vs Siigo (Alegra blog, interested party)](https://blog.alegra.com/colombia/alegra-vs-siigo-colombia/); [ItsQuery comparison](https://blog.itsquery.com/posts/siigo-vs-alegra-erp-pymes-colombia-2026/)
- **Siigo WhatsApp invoicing:** launched May 2025. Users issue DIAN-valid invoices from WhatsApp and get a link once DIAN approves; it is paid — [Siigo](https://www.siigo.com/facturacion-electronica-whatsapp/); [Mobile Time](https://mobiletime.la/noticias/14/05/2025/siigo-facturacion-por-whatsapp/); [Descubre.vc](https://www.descubre.vc/noticia/siigo-lanza-facturaci-n-electr-nica-por-whatsapp-en-colombia-2025-05-13); [America Retail](https://americaretail-malls.com/paises/colombia/facturacion-electronica-por-whatsapp-en-colombia/)
- Siigo has a dedicated page for independientes — [Siigo](https://www.siigo.com/factura-electronica-para-independientes/)
- **Facturatech** sells e-invoicing through franchises (sponsored content) — [Portafolio](https://www.portafolio.co/contenido-patrocinado/facturatech-transforma-la-facturacion-electronica-con-franquicias-626200)
- POS market comparisons (7 POS systems, 2026 prices) — [Scrampi](https://scrampi.com/mejor-pos-colombia/); [Scrampi pricing](https://scrampi.com/blog/cuanto-cuesta-sistema-pos-colombia/)
- World Office desktop plans — [worldoffice.com.co](https://worldoffice.com.co/planesEscritorio.html)
- Bold appeared only as content ("5 pasos para cumplir"), with no evidence of a WhatsApp e-invoicing product — [Impacto TIC](https://impactotic.co/tecnologia/colombia-avanza-en-la-simplificacion-de-la-facturacion-electronica/)

### Inferences
- Pricing floor: COP 0 (DIAN) to about COP 10k–18k per month, with a 1.27M+ incumbent base heavily captured by Siigo, Alegra, and accountants' tools. Accountants are the gatekeepers, since many microbusinesses use whatever their contador picks.
- Verdict for a solo founder: standalone e-invoicing SaaS is crowded and commoditized. WhatsApp is already taken by Siigo. Possible niches:
  1. documento soporte + nómina electrónica for 1–3 employees, for independientes who already invoice;
  2. a "facturar + cobrar" bundle (invoice plus payment link plus reminders), where the money is in payments rather than invoices;
  3. vertical embedding, e.g. PH: copropiedades issue documento soporte and nómina electrónica for porteros, todero and aseo staff, which pairs naturally with idea A;
  4. building on an authorized proveedor tecnológico's API rather than becoming a proveedor tecnológico (lower regulatory burden).

### Gaps
- Pricing and traction for Treinta, Facture, Bold, Loggro, Factus, and Dataico were not found in this pass.
- The number of authorized proveedores tecnológicos in 2026 was not retrieved (DIAN publishes a list).
- No data on informales converting due to enforcement (conversion rates).
