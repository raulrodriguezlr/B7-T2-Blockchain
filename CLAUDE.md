# CLAUDE.md: práctica B7-T2 Blockchain (MIAX Digital Asset Street)

Contexto y reglas de trabajo de esta práctica, **iguales para todo el equipo**. Claude Code carga este fichero solo al abrir el repo. Es autocontenido: no hace falta instalar agentes ni tener un CLAUDE.md global, y si el global de alguien lo contradice, manda este.

"El usuario" es la persona del equipo que lleva la sesión.

## 1. Contexto

- Asignatura: Blockchain y activos digitales, MIAX, Bloque 7, T2. Profesor: David Chavarri Elduayen. Sesiones: 4, 5 y 10 de diciembre de 2026.
- Material (no está en el repo, solo lectura). Las rutas valen si se clona dentro de la misma estructura de carpetas; si no existen, se pide el fichero al usuario:
  - `../MIAX DigitalAssetStreet · Ficha de entrega y manual del alumno.docx`: enunciado y ficha que se entrega. **Ante cualquier duda manda la ficha**, no lo dicho en clase.
  - `../../Guia_Blockchain_Sesiones_I_III.html`: guía de estudio. Secciones 09 (ERC-20 en Remix), 14 (AMM) y 24 a 27 (práctica paso a paso).
  - `../../transcripciones.txt`: VTT de las tres sesiones. El taller está en la tercera, desde `01:16:55`.
  - `../../MIAX.B1 ...pdf` y `../../MIAX.B2 ...pdf`: slides.

## 2. Qué pide la práctica

Usar la dApp https://miax.truecrimeando.com en **Sepolia**, completar hasta 12 pasos y rellenar la ficha con evidencias (hashes, direcciones, capturas) y explicaciones breves. **El enunciado no pide código**: lo que se programe en este repo es apoyo o ampliación.

| Bloque | Pasos | Puntos |
|---|---|---|
| A. Identificación y reservas | 1 wallet, 2 gas y 10.000 mEUR, 3 ERC-20 en Remix, 4 mercado en Factory | 4 |
| B. Operar y observar | 5 compra ajena (0,5), 6 venta (0,5), 7 tres lecturas del precio (1) | 2 |
| C. Verificar en la cadena | 8 Etherscan, 9 activos en MetaMask | 2 |
| D. Pase NFT y conclusión | 10 reclamar (0,5), 11 mostrar (0,5), 12 conclusión (1) | 2 |

- Cada paso puntúa por separado y en proporción a lo entregado. La rentabilidad no cuenta.
- Entrega: `Ficha MIAX - Nombre Apellido.docx`, una por persona. La ficha no indica fecha ni canal: pendiente de confirmar con el profesor.
- Evidencia = hash de transacción (`0x` y 64 caracteres) o enlace a Sepolia Etherscan. Los hashes están en el recibo de cada operación, en Portfolio, "Mis recibos" (solo en el navegador usado) y en `https://sepolia.etherscan.io/address/<dirección>`, columna Method.

### Roles y requisitos

- Se trabaja por parejas: el **emisor** despliega el token y el **analista** comprueba en Etherscan la dirección, el suministro de 10.000 y el saldo del emisor. El paso 3 cuenta para los dos.
- Una reclamación de mEUR y un mercado por wallet.
- Operar en el mercado propio **no cuenta** para los hitos.
- Hitos del Passport: mercado del equipo abierto, compra en mercado ajeno y venta en mercado ajeno. Dan derecho al pase NFT. Si falta alguno (por ejemplo, al analista), se pulsa "Solicitar excepción" y la concede el profesor.

### Los 12 pasos

| Paso | Qué hacer | Qué se anota en la ficha |
|---|---|---|
| 1. Wallet (1) | Instalar MetaMask desde metamask.io, crear una wallet o cuenta exclusiva, activar redes de prueba y elegir Sepolia | Dirección, red y captura sin la frase de recuperación |
| 2. Gas y mEUR (1) | Minar 0,05 SepETH en https://sepolia-faucet.pk910.de/, conectar la dApp y pulsar "RECLAMAR 10.000 mEUR" | ETH recolectado, hash de la reclamación y saldo de mEUR |
| 3. ERC-20 (1) | Factory, "plantilla en Remix". Compilar con 0.8.30, desplegar con MetaMask en Sepolia indicando nombre y símbolo | Nombre, símbolo, dirección del token y hash del despliegue |
| 4. Mercado (1) | Factory: pegar el token, elegir profundidad 1.000/1.000 o 2.000/2.000, autorizar token, autorizar mEUR y crear mercado | Número y símbolo, profundidad, reservas iniciales y hash de la creación |
| 5. Compra (0,5) | En un mercado ajeno o de demostración: **anotar el precio**, comprar (por ejemplo 100 mEUR), autorizar y comprar | Mercado, mEUR entregados, tokens previstos y recibidos, hash de la compra |
| 6. Venta (0,5) | **Anotar el precio** tras la compra. En el mismo mercado, vender el 50 % de los tokens | Tokens vendidos, mEUR previstos y recibidos, hash de la venta |
| 7. Precio (1) | **Anotar el precio** por tercera vez, tras la venta | Los tres precios y, en 1-2 frases, por qué sube al comprar y baja al vender |
| 8. Etherscan (1) | Abrir la compra: estado Success, From, To, Transaction Fee y ERC-20 Tokens Transferred | Bloque, contrato, gas en ETH, mEUR que salen, tokens que entran y, en 1-2 frases, qué se paga en ETH y en mEUR y por qué la autorización va aparte |
| 9. MetaMask (1) | Importar mEUR y el token comprado, y comparar con Portfolio | Saldos, símbolo y dirección del token, si coinciden y por qué, y captura |
| 10. Pase NFT (0,5) | Con los tres hitos (o excepción), "Reclamar NFT" | ID del pase, hash de la reclamación y, si aplica, hash de la solicitud de excepción o requisito que faltaba |
| 11. Mostrar el pase (0,5) | Página Pases: copiar enlace y "Ver en Blockscout" | Enlace de la galería, enlace de Blockscout y si el titular es la wallet propia |
| 12. Conclusión (1) | Redactar unas líneas | Cómo se forma el precio en un mercado automático, qué aporta verificar en la cadena y qué se haría distinto |

### Errores que hay que evitar

- No anotar el precio en los tres momentos (antes de comprar, tras comprar, tras vender): el paso 7 depende de ello.
- Entregar el hash de `approve` en lugar del de `createPool`, `buy` o `sell`.
- Desplegar en Ethereum real: si la comisión sale en dólares, se cancela y se cambia a Sepolia.
- Dar por perdido un token que MetaMask no muestra: hay que importarlo con la dirección del contrato.
- Olvidar que la liquidez aportada al mercado propio queda inmovilizada hasta que el profesor lo cierre.

## 3. Datos técnicos

| Dato | Valor |
|---|---|
| Red | Sepolia, chain id 11155111 |
| mEUR (MIAXEuro) | `0x9eb38bee90df0435a1e58bcffb1b3234f2880453` |
| Contrato del mercado | `DigitalAssetStreetMarket` (dirección: se anota en el paso 8) |
| Compilador | Solidity 0.8.30 |
| Token del equipo | ERC-20, 18 decimales, emisión fija de 10.000 a la wallet que despliega |
| Pool | Producto constante `x * y = k`, sin comisión, 1.000/1.000 o 2.000/2.000 |
| Precio marginal | mEUR del pool / tokens del pool |
| Pase | ERC-721 intransferible |
| Explorador | https://sepolia.etherscan.io |

Comprobación rápida del pool 1.000/1.000: comprar 100 mEUR da 90,909 tokens y deja el precio en 1,21; vender después la mitad da 52,381 mEUR y lo deja en 1,0975. Sirve como caso de test.

## 4. Seguridad (no negociable)

- Nunca se pide, lee, escribe ni registra una **frase de recuperación** ni una **clave privada**. Tampoco en `.env`, tests, capturas o logs.
- Todo despliegue y toda transacción los **firma el usuario en MetaMask**. Los agentes preparan código, parámetros e instrucciones, pero no firman ni envían.
- Solo Sepolia. Si una comisión aparece en dólares, la red es la equivocada: se cancela.
- Las claves de RPC o de Etherscan van en `.env` (ignorado por git), con un `.env.example` sin valores.
- Nunca se inventan evidencias: un hash, saldo o precio se copia de la cadena o se deja vacío.
- Las respuestas abiertas de la ficha las redacta el usuario con sus datos. Se puede ayudar a revisarlas.

## 5. Estado y estructura del repo

A 18/12/2026 el repo solo contiene `README.md`. Stack y estructura están **sin decidir**: se acuerdan con el usuario antes de crear nada. Propuesta de partida, solo si se llega a programar:

```
contracts/   # Solidity
src/         # Python: simulador del AMM, lectura de eventos (solo lectura)
tests/       # pytest, sin red
notebooks/   # exploración; la lógica vive en src/
docs/        # evidencias y notas, sin datos sensibles
```

## 6. Cadena de trabajo al programar

Obligatoria cada vez que se toca código, salvo que el usuario diga "sin cadena".

| Paso | Quién | Qué hace |
|---|---|---|
| 0. Plan | Agente principal (Opus) con el usuario | Lee el código, acota la tarea y escribe el plan. Decide y orquesta. |
| 1. Código | `miax-coder` (Sonnet) | Implementa el plan y nada más. |
| 2. Auditoría | `miax-auditor` (Sonnet) | Señala fallos, por gravedad. No edita. |
| 3. Corrección | `miax-fixer` (Sonnet) | Aplica solo los hallazgos del auditor. |
| 4. QA | `miax-qa` (Sonnet) | Ejecuta de punta a punta y prueba casos reales y bordes. No edita. |
| 5. Test | `miax-tester` (Sonnet) | Escribe y ejecuta tests; reporta la salida tal cual. |

- Los `miax-*` son **roles definidos aquí abajo**, no agentes instalados. Para cada paso, el agente principal lanza un subagente de propósito general con modelo Sonnet y le pasa en el brief: el bloque de su rol (copiado entero), las reglas comunes, el plan y los ficheros afectados.
- Van en serie, siempre en Sonnet, nunca en paralelo sobre los mismos ficheros.
- Si el auditor marca un BLOQUEANTE, tras el fixer se repite la auditoría una vez.
- Los fallos de QA o tester vuelven al fixer. Tras dos vueltas sin arreglo, se para y se avisa.
- Al final el agente principal revisa el diff y resume.
- Una tarea cada vez: no se amplía alcance ni se encadena la siguiente sin que el usuario lo pida.
- Briefs e informes entre agentes en **modo caveman**: frases cortas, sin relleno, toda la sustancia técnica. Código, rutas, comandos y errores, exactos.
- Skills de apoyo, si están instaladas: `senior-engineer` para código, `frontend-design` para interfaces. Si no, se sigue sin ellas.

### Reglas comunes a todos los roles

- Leer antes este `CLAUDE.md`, sobre todo las secciones 3, 4, 7 y 8.
- Nunca claves privadas ni frases de recuperación. No se firman ni envían transacciones.
- No se hace commit ni push.
- Si falta una decisión o hay que salirse de la tarea, se para y se pregunta.

### `miax-coder`

- Implementa el plan aprobado, ni una línea más. Sigue los patrones del código existente.
- Otro problema visto por el camino se anota en el informe, no se arregla.
- Si el plan resulta incorrecto a mitad, para y lo dice.

```
FICHEROS: rutas tocadas
QUÉ HACE: 2-3 frases cortas
FUERA DE ALCANCE: visto y no tocado
DUDAS: decisiones tomadas por cuenta propia
```

### `miax-auditor`

No edita ningún fichero. Comprueba, por orden de importancia:

1. **Secretos y firmas**: claves o frases en código, tests o logs; código que firme sin el usuario; red distinta de Sepolia.
2. **Corrección**: que haga lo que dice el plan. Decimales y unidades base, redondeos, `float` en importes, invariante `x * y = k`, mínimo aceptado, pool vacío, cantidad cero.
3. **Seguridad del contrato**: reentrada, control de acceso, `approve` ilimitado, retornos sin comprobar, emisión no fija.
4. **Regresiones y compatibilidad**: quién usa lo cambiado, Solidity 0.8.30, Windows.
5. **Alcance**: si toca algo que el plan no pedía.
6. **Reglas** de las secciones 7 y 8.

No propone cambios de estilo que no alteren el comportamiento y no felicita. Una línea por hallazgo, lo más grave primero, o `SIN HALLAZGOS`:

```
ruta/fichero:LÍNEA [BLOQUEANTE|IMPORTANTE|MENOR] problema. arreglo.
```

### `miax-fixer`

- Aplica los hallazgos recibidos (auditor, QA o tester). Un hallazgo, un arreglo: no agrupa ni amplía.
- Si un hallazgo parece equivocado, no lo aplica y explica el motivo.

```
[APLICADO|RECHAZADO|BLOQUEADO] hallazgo: qué se ha hecho, o por qué no
```

### `miax-qa`

- No edita. Saca del plan los criterios de aceptación y ejecuta el flujo real con datos pequeños y carpeta temporal.
- Prueba el camino feliz y bordes reales: entrada vacía, fichero que no existe, argumentos inválidos, rutas con espacios y tildes.
- Revisa mensajes de error y códigos de salida. No da por bueno lo que no ha ejecutado.

```
CRITERIOS: criterio: OK | FALLA | NO PROBADO
COMANDOS: lo ejecutado, exacto
FALLOS: salida literal
```

### `miax-tester`

- Escribe los tests en `tests/` y los ejecuta. Ninguno toca la red: las respuestas RPC se simulan.
- Cubre camino feliz, bordes (cantidad cero, saldo insuficiente, pool vacío), regresiones de lo señalado por el auditor y determinismo.
- Si hay AMM: `k` no decrece, comprar sube el precio, vender lo baja, y se cumplen los valores de la sección 3.
- No toca código de producción para que pase un test. Nunca reporta verde algo que está en rojo.

```
COMANDO: test ejecutado
RESULTADO: N passed, M failed, K skipped
FALLOS: salida literal, sin interpretar
COBERTURA: qué se ha testeado y qué no, y por qué
```

## 7. Código

- Nombres de código en **inglés**; comentarios, docstrings, commits y documentación en **castellano**.
- Type hints en funciones públicas.
- Docstrings de una o dos frases, sin secciones `Parameters` / `Returns` / `Examples`.
- Comentarios breves, estilo telegrama, solo para orientar o aclarar lo no obvio.
- Sin rutas absolutas: todo relativo a la raíz del repo o desde config.
- Umbrales como parámetros con valor por defecto explícito. Semillas fijas en lo aleatorio.
- Cantidades on-chain como **enteros en unidades base** (`10**18`), nunca `float`. Se convierte solo al mostrar.
- Solidity: versión 0.8.30, OpenZeppelin para estándares, errores y eventos explícitos, `nonReentrant` o patrón checks-effects-interactions si hay transferencias.
- Los tests no tocan la red. Lo que lea de Sepolia se prueba una vez a mano antes de entregar.
- Se refactoriza en vez de duplicar, sin convertir un cambio pequeño en mil líneas.
- No se instala una dependencia sin decirlo antes.

## 8. Formatos de redacción (comentarios, markdown, notebooks, ficha)

- Prohibida la primera persona: forma impersonal con "se" ("se despliega", "se observa"). Excepción: las respuestas personales de la ficha, donde decide el usuario.
- Ninguna alusión a la IA.
- Sin relleno, sin listas de emojis, sin tono de folleto.
- Prohibidos el guion largo y el semilargo: se usan paréntesis, comas o dos puntos.
- En notebooks, cada bloque lleva una celda markdown con qué se hace y por qué, y se entrega ejecutado.

## 9. Git

- No se hace commit ni push sin que el usuario lo pida.
- Mensaje en castellano, en imperativo y explicable en una línea. Si no cabe, son dos commits.
- Prohibido atribuir nada a Claude o Anthropic: ni `Co-Authored-By`, ni pie "Generated with Claude Code".
- No se versionan `.env`, la ficha rellena ni capturas con datos personales.
