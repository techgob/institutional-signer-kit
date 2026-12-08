# Institutional Signer Kit

**Un registro con guardas y certificado de hito en Soroban.**

*La red rechaza el paso que se sale del orden del procedimiento, y cada paso cumplido deja un certificado de hito que un desembolso puede exigir. Firman cargos públicos, sin tener XLM, el activo nativo de Stellar.*

[English](README.md) · [Statement of Work](docs/statement-of-work.md) · Apache-2.0

Este README sigue la estructura del Statement of Work (SOW), el documento de alcance presentado a las Instawards del Stellar Community Fund. Cada sección es un resumen. El texto completo está en [`docs/statement-of-work.md`](docs/statement-of-work.md).

---

## 1. Información del proyecto y del equipo

| Campo | Valor |
|---|---|
| Postulante | Kevin Alexander Soto Burgos (@kasbsquall), Perú |
| Equipo | Kevin Alexander Soto Burgos, desarrollo (arquitectura técnica, implementación en Soroban, separación firmante-pagador, ingesta y verificador) · Nadinne Canto Novoa (@techgob), Directora TechGob, dueña de producto (alcance, aceptación de entregables, máquina de estados derivada del marco normativo, contrato de datos, relación institucional) |
| Capítulo de embajadores | Stellar Peru |
| Recorrido interactivo | [signerkit.govtechpe.work](https://signerkit.govtechpe.work) |
| Video de demostración | [youtu.be/Pel8UScd8x4](https://youtu.be/Pel8UScd8x4) (1:41) |
| Red | Stellar Testnet (Soroban) |
| Origen del caso de uso | Taller con la Secretaría de Gobierno y Transformación Digital de la Presidencia del Consejo de Ministros (SGTD-PCM) y su Red Nacional de Laboratorios de Innovación Digital. Se prueba sobre documentos ya publicados por la Municipalidad Provincial de Tocache (San Martín) y la Municipalidad Distrital de La Punta (Callao) |
| Dependencia de terceros | Ninguna para cerrar el sprint. Cada criterio de aceptación depende solo del equipo, y los documentos que se anclan ya están publicados |
| Sprint | Del 14 de diciembre de 2026 al 12 de enero de 2027, sujeto a la resolución y a la confirmación del Chapter Lead |
| Monto solicitado | USD 5 000 |

## 2. Visión general e intención de la instaward

### 2.1 Propósito

Este sprint construye en Soroban el registro del ciclo del presupuesto participativo de dos municipalidades peruanas que representan los dos modelos predominantes de formalización del ciclo: ordenanza única, y ordenanza marco con decreto de alcaldía anual. Es un contrato con guardas: una transición que se salta un paso del procedimiento es rechazada por la red. Cada paso cumplido produce un certificado de hito, una consulta de solo lectura que otro contrato puede exigir como precondición de un desembolso.

El registro lo firman cargos públicos con el Institutional Signer Kit, un componente abierto y reutilizable que permite a una institución autorizar invocaciones en Soroban con saldo cero en XLM, sin partida presupuestal y sin custodia de activos. Soroban firma las entradas de autorización de forma independiente del sobre de la transacción, de modo que quien autoriza y quien paga la comisión pueden ser cuentas distintas. Las guardas comprueban el orden de los pasos, que el ciclo esté abierto, que una apertura no se repita y las fechas del flujo de firma. No evalúan si un acto es legal: el registro documenta hechos.

### 2.2 Punto de partida: lo que ya es público y verificable

| Pieza del kit | Estado hoy |
|---|---|
| 1. Firma por rol y ciclo: las claves pertenecen a cargos y períodos, no a personas | **Probada en testnet**, con una cuenta de rol en 0 XLM y una cuenta con passkey cuya clave rota por ciclo |
| 2. Relayer con política restringida: el pagador solo transmite invocaciones autorizadas, con tope de gasto y límite de frecuencia | **Construido, con nueve pruebas automatizadas que pasan en integración continua** (pull request #11). Tres casos corridos en testnet. Los rechazos por contrato, rol y límite de frecuencia están probados contra un doble de la red |
| 3. Trazabilidad entre comisión y autorización: cada comisión queda enlazada a la entrada firmada que la originó | **Probada**, sin claves, sobre transacciones confirmadas (comprobaciones C1 a C6) |
| 4. Autorización portátil: cualquier tercero puede transmitir una entrada publicada, y el operador no puede censurar | **Probada en testnet** |

| Evidencia | Enlace |
|---|---|
| Separación firmante-pagador en testnet | [`8ba16039…7e5f`](https://stellar.expert/explorer/testnet/tx/8ba160396082e0ac29dc0324e96a119a90f99c2e9fd9a10aa2941746c14e7e5f) |
| Autorización firmada por rol, publicada como XDR y transmitida por un tercero | [`fb284c5b…b8dd`](https://stellar.expert/explorer/testnet/tx/fb284c5b28ce79738db571107c0f8ce0906fd7d48bb39b09e1282d0c2a64b8dd) |
| Todas las corridas registradas, con hashes, ledgers y comisiones | [`evidence/transacciones.md`](evidence/transacciones.md) |

El registro del ciclo está especificado y probado fuera de la cadena: una máquina de estados con 14 transiciones (T0 a T13) en 8 hitos, guardas G1 a G12 y reglas de sustitución R1 a R7 ([`docs/maquina-estados.md`](docs/maquina-estados.md)), un contrato de datos con 7 casos de prueba en integración continua, la ingesta validada en T0 contra la ordenanza real de Tocache, y el registro de decisión de arquitectura ADR-001, que decide imponer las transiciones con contratos Soroban. Las guardas están especificadas y el contrato todavía no está desplegado.

### 2.3 Nivel de madurez

En la escala de niveles de madurez tecnológica de la Comisión Europea:

| Objeto | Al iniciar el sprint | Al cerrar el sprint |
|---|---|---|
| Signer Kit, el componente reutilizable | 4 | 5, con las piezas de firma defendibles en 6 |
| Registro del ciclo, la aplicación | 2 | 5 para el tramo T0 a T4 |

Está por encima de una prueba de concepto porque las condiciones las fija la norma, los documentos son reales, la reproducción desde un clon limpio es un criterio de aceptación y el costo se mide. No confiere validez jurídica, y no reemplaza a Firma Perú ni al Portal de Transparencia Estándar: los complementa.

## 3. Problema y objetivo

Ninguna municipalidad peruana puede comprar, custodiar ni rendir cuentas de un criptoactivo solo para pagar comisiones de red. Hacerlo exige un proceso de contratación, una partida presupuestal, reglas de custodia de claves y rendición ante la Contraloría, y choca con el principio de unidad de caja del sistema de tesorería. Ahí mueren la mayoría de los pilotos de blockchain público, antes de discutir arquitectura.

El presupuesto participativo muestra por qué falta esta pieza. Stellar ya puede responder **quién recibió** un pago. Nadie responde **quién decidió, con qué acto y bajo qué regla**. Las dos municipalidades del caso:

| | Tocache (provincial) | La Punta (distrital) |
|---|---|---|
| Formalización del ciclo | Ordenanza única | Ordenanza marco más decreto de alcaldía anual |
| Publicación | Sin actas ni informes finales | Cinco ciclos completos en línea |
| Firma | Manuscrita y luego escaneada | Siete certificados digitales |
| Presupuesto de inversión 2025 | S/ 41,3 M | S/ 2,7 M |
| Ejecución 2025 | 74,9 % | 90,9 % |

A ninguna le falta capacidad de gasto. A las dos les falta una cadena de evidencia que conecte lo que los vecinos acordaron con lo que efectivamente se hizo.

**Objetivo.** En 30 días, en Stellar Testnet:

1. **Signer Kit v1** completo, con los cinco casos de rechazo del relayer corridos en testnet y `sign-auth-entry` generalizado a cualquier contrato y función
2. el **registro del ciclo T0 a T4** con las guardas G1, G2, G6 y G7, en el que un paso omitido falla en la red, más el **certificado de hito** demostrado con un contrato consumidor
3. las **dos aperturas reales del ciclo en testnet**, una por municipalidad, con las dos variantes de génesis que produce la norma
4. el **verificador en vivo y la medición de comisiones sobre T0 a T4**, reproducibles desde un clon limpio sin intervención del equipo.

## 4. Alcance del trabajo

**Alcance de esta postulación a instaward:** el primer tramo del ciclo.

| T0 | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| ordenanza aprobada | vigente | convocado | acreditación cerrada | taller realizado |

| Entregable | Qué lo cierra |
|---|---|
| E1 — Signer Kit v1 completo | Los cinco casos de rechazo del relayer corridos en testnet. Un rol en 0 XLM autoriza una invocación a un contrato distinto del de ejemplo, pagada por el relayer y conforme en C1 a C6. El kit se instala desde un clon limpio siguiendo solo el README |
| E2 — Registro del ciclo T0 a T4 con guardas y las dos aperturas reales | La red rechaza un paso omitido, un ciclo duplicado, una transición sin ciclo y un rol firmante equivocado. Las dos aperturas reales se confirman en testnet: la Ordenanza 001-2026-MPT de Tocache y el Decreto de Alcaldía 002-2026-MDLP/AL de La Punta. El contrato consumidor funciona solo cuando el hito existe |
| E3 — Verificador en vivo y medición de comisiones | El procedimiento de reproducción del README obtiene, desde un clon limpio y sin las credenciales del equipo, la huella, el compromiso y la comisión de al menos una transición por municipalidad. Se publica un resumen de costos generado desde los hashes de transacción |

Que un revisor externo repita la verificación, y que la SGTD o las municipalidades respondan al resumen de costos, son resultados deseados que no condicionan el cierre.

**Excluido de todo el programa:** despliegue en mainnet y auditoría externa de seguridad, cualquier transferencia de valor, stablecoin o desembolso, una ceremonia de passkey con un autenticador físico, la integración con el Sistema Integrado de Administración Financiera (SIAF), el Sistema Electrónico de Contrataciones del Estado (SEACE) o el aplicativo del Ministerio de Economía y Finanzas (MEF), y el almacenamiento de documentos en la cadena o en el repositorio.

## 5. Plan de ejecución de 30 días

| Semana | Foco |
|---|---|
| 1 (14 al 18 de diciembre) | Las dos decisiones de arquitectura: `sign-auth-entry` generalizado y la decisión de almacenamiento del registro, ejercida sobre un ciclo de prueba desechable después del reinicio de testnet del 16 de diciembre |
| 2 (21 al 24 de diciembre) | T1 a T4 en orden, las guardas G7 y G6, y el contrato consumidor |
| 3 (28 al 31 de diciembre) | Las dos aperturas reales, cierre de la inconsistencia INC-01, política de renta de estado y cierre del kit |
| 4 (4 al 12 de enero) | Verificador en vivo, medición de comisiones y resumen de costos, pruebas de punta a punta, video actualizado y nota de preparación para mainnet |

Puntos de control al final de las semanas 1 y 3. Las reglas que vienen de la especificación no se abandonan por conveniencia de implementación.

## 6. Evidencia de cumplimiento

Cada entregable cierra con evidencia que se puede comprobar desde el repositorio: una versión etiquetada del Signer Kit v1 y las filas en testnet de los nuevos rechazos (E1), el identificador del contrato del registro, los hashes de las dos aperturas y de los pasos rechazados, y el informe de pruebas por guarda (E2), y el verificador en vivo, la salida de la reproducción por ciclo municipal y el resumen de costos (E3). La integración continua queda en verde en el commit de la versión, y donde el repositorio no registra un valor dice `SIN DATO`.

## 7. Alineación con los sprints siguientes

| Sprint | Alcance |
|---|---|
| **1 — esta instaward** | Registro T0 a T4 con G1, G2, G6 y G7, certificado de hito, las dos aperturas reales, Signer Kit v1, verificador y medición de comisiones |
| **2** | T5 a T8 con las guardas G8 y G10, e ingesta de los cinco ciclos publicados de La Punta |
| **3** | Verificador ciudadano completo, transiciones de nivel proyecto T9 a T13 con la sustitución R1 a R7, y perfil del Programa del Vaso de Leche |

Especificado para sprints posteriores: tokenización con un token no transferible por proyecto sobre el estándar SEP-50, y multifirma por rol y ciclo (guarda G9). El camino a mainnet pasa por una auditoría externa y una postulación al SCF Build Award.

## 8. Métricas de éxito

| Métrica | Hoy | Meta del sprint |
|---|---|---|
| Casos de rechazo del relayer corridos en testnet | 2 de 5 | 5 de 5 |
| Guardas ejecutadas en testnet | 0 | 4 |
| Variantes de génesis con apertura real en testnet | 0 | 2 |
| Transiciones inválidas rechazadas por la red | 0 | 100 % de los casos de prueba |
| Reproducciones desde un clon limpio, sin las credenciales del equipo | 0 | Al menos 1 por ciclo municipal |
| Datos personales en cargas ancladas | 0 | 0 |

## 9. Riesgos, dependencias y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Verificación de identidad (KYC) previa al desembolso | La documentación queda reunida antes de enviar la postulación. El plan de trabajo no depende del desembolso para arrancar |
| Reinicio de testnet el 16 de diciembre, tercer día del sprint | El sprint despliega después del reinicio. Las corridas previas están automatizadas y se repiten justo después |
| Una guarda no es implementable tal como está especificada | Cambio propuesto por pull request y aprobado por la dueña de producto |
| Un operador único concentra poder | Las entradas se publican y cualquier tercero puede transmitirlas. El traspaso de operador ya está probado |

## 10. Protección de datos y seguridad

Solo se anclan documentos públicos por mandato legal. Nunca datos personales, ni la huella de un identificador personal. Las claves pertenecen a roles y ciclos, no a personas, y ninguna tiene fondos. Una clave de rol comprometida solo puede firmar las transiciones asignadas a su rol, en el orden que exigen las guardas, y se reemplaza por rotación sin cambiar la dirección del rol. La clave del operador no puede autorizar nada en nombre de un rol. El esquema hace cumplir la protección de datos de forma estructural: rechaza campos no declarados y falla si un nombre de campo sugiere un dato personal. Ver [docs/proteccion-datos.md](docs/proteccion-datos.md) y la sección 10 del [Statement of Work](docs/statement-of-work.md).

---

## Cómo ejecutarlo

```bash
pip install "jsonschema[format]"

# contrato de datos: 7 casos de prueba, todos deben pasar
python3 data-contract/validar_ingesta.py --pruebas

# validar una ordenanza real contra el esquema
python3 data-contract/validar_ingesta.py data-contract/ejemplo_ordenanza_001-2026-MPT.json

# verificador local y conformidad: 7 casos de prueba
python3 -m unittest discover verifier
```

El segundo comando reporta la ordenanza como `observado` y lista las 16 inconsistencias halladas en el documento real. Ese es el resultado esperado: el validador bloquea el anclaje mientras la huella no se verifique contra la fuente oficial.

Para reproducir en testnet la firma sin XLM (HU-01), el traspaso de operador y la rotación con passkey, sigue `signer-kit/README.md`. Para comprobar que las transacciones de un operador son conformes, o un documento contra su compromiso, ver `verifier/README.md`.

## Mapa del repositorio

| Ruta | Contenido |
|---|---|
| `signer-kit/` | El componente: firma de autorizaciones y relayer |
| `contracts/` | Contratos Soroban: génesis del ciclo y guardas |
| `data-contract/` | Esquema JSON con reglas de admisión por campo, validador en dos capas y casos de prueba |
| `planning/` | El plan de sprint como datos validados, no como prosa |
| `evidence/` | Huellas y enlaces de documentos oficiales y transacciones |
| `docs/` | Statement of Work, máquina de estados, regla de protección de datos, decisiones de arquitectura |
| `demo/` | Recorrido estático de los ocho hitos, construido desde la especificación y la evidencia registrada |

## Licencia y créditos

Apache-2.0. Ver [AUTHORS.md](AUTHORS.md).

Desarrollado por [TechGob](https://techgob.cl) — TECH GOB CONSULTORA EN TRANSFORMACIÓN DIGITAL Y TECNOLOGÍAS EMERGENTES SpA, Chile.
