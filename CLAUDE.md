# CLAUDE.md: práctica B7-T2 Blockchain (MIAX Digital Asset Street)

Contexto y reglas de trabajo de esta práctica. Manda sobre el CLAUDE.md global donde lo contradiga de forma explícita (por ejemplo, aquí la cadena usa los agentes `miax-*`); en lo demás valen las reglas globales.

## 1. Contexto

- Asignatura: Blockchain y activos digitales, MIAX, Bloque 7, T2. Profesor: David Chavarri Elduayen. Sesiones: 4, 5 y 10 de diciembre de 2026.
- Material (fuera del repo, solo lectura, rutas relativas a la raíz del repo):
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
- Entrega: `Ficha MIAX - Nombre Apellido.docx`. La ficha no indica fecha ni canal: pendiente de confirmar con el profesor.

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
| 4. QA | `dev-qa` (Sonnet, agente global) | Ejecuta de punta a punta y prueba casos reales y bordes. No edita. |
| 5. Test | `miax-tester` (Sonnet) | Escribe y ejecuta tests; reporta la salida tal cual. |

- Los `miax-*` están en `.claude/agents/`, adaptados de los del TFM a esta práctica.
- Van en serie, siempre en Sonnet, nunca en paralelo sobre los mismos ficheros.
- Si el auditor marca un BLOQUEANTE, tras el fixer se repite la auditoría una vez.
- Los fallos de QA o tester vuelven al fixer. Tras dos vueltas sin arreglo, se para y se avisa.
- Al final el agente principal revisa el diff y resume.
- Una tarea cada vez: no se amplía alcance ni se encadena la siguiente sin que el usuario lo pida.
- Briefs e informes entre agentes en **modo caveman**. Código, rutas, comandos y errores, exactos.
- Skills: `senior-engineer` para código, `frontend-design` para interfaces, `guia-studio` para guías de estudio.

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
