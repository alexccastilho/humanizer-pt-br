# Humanizer pt-BR

[Português](README.md) · [English](README.en.md) · **Español**

Skill para Claude que quita el aire de IA a los textos en **portugués de Brasil**. Elimina las rayas usadas como inciso, los clichés ("vale ressaltar", "alavancar", "um verdadeiro marco"), las fórmulas como "não é X, é Y" ("no es X, es Y") y el relleno en general, y reescribe con voz natural sin cambiar el contenido. Funciona en **Claude Code** y en **claude.ai**.

Creada y mantenida por **Alex Camacho Castilho**.

> La skill está hecha y probada para portugués de Brasil. No traduce: si necesitas un texto en portugués, tradúcelo primero y humanízalo después. Puedes escribir el pedido en español, pero la skill tiene la instrucción de hablarte en portugués.

> Hasta la v2.0.0 este proyecto se llamaba `humanizer-token-optimizer-pt-br`. El nombre cambió en la v3.0.0 porque el benchmark mostró que la skill no ahorra tokens: cuesta cerca de un 60% más por pedido que Claude sin la skill. La mejora es de calidad y de fidelidad, no de costo. Mira [cómo actualizar](#actualizar-desde-la-v2).

## Qué hace

- **Conserva el contenido.** No inventa hechos, números, fuentes ni ejemplos, y no cambia la fuerza de las afirmaciones. Cuando el texto se apoya en "los expertos afirman" sin fuente, avisa en lugar de inventar una.
- **Protege lo que no se debe tocar.** Las citas directas, el código, las URL, los correos, las @menciones, los #hashtags, los nombres y marcas (P&D, Johnson & Johnson), los números, las fechas, los intervalos (10-20) y los términos técnicos o jurídicos se copian sin cambios.
- **Corta las marcas de IA con criterio.** Elimina fórmulas, aperturas y cierres prefabricados y relleno, pero mantiene las afirmaciones del original y el uso técnico de las palabras ("otimizar a query" se queda donde está).
- **Entrega solo el texto.** Sin preámbulo, sin "si quieres, puedo ajustarlo" y sin lista de cambios. El texto final suele quedar más corto que el original.
- **Se ajusta al canal.** LinkedIn, Instagram, X, correo corporativo, blog, WhatsApp y nota de prensa.

## Ejemplo

| Antes | Después |
|---|---|
| Não é só um app de notas — é um verdadeiro aliado que organiza suas ideias. | O app de notas organiza suas ideias. |
| O time — que já estava sobrecarregado — recusou. | O time, já sobrecarregado, recusou. |
| Vale ressaltar que os resultados foram positivos. | Os resultados foram positivos. |

## Instalación

### Claude Code (plugin)

Dentro de una sesión de Claude Code:

```
/plugin marketplace add alexccastilho/humanizer-pt-br
/plugin install humanizer-pt-br@alexccastilho-humanizer
```

O desde la terminal:

```bash
claude plugin marketplace add alexccastilho/humanizer-pt-br
claude plugin install humanizer-pt-br@alexccastilho-humanizer
```

Para actualizar después: `claude plugin marketplace update alexccastilho-humanizer`.

### Claude Code (manual)

Copia la carpeta `skills/humanizer-pt-br` en `~/.claude/skills/` (vale para todos los proyectos) o en `.claude/skills/` dentro de un proyecto. La skill se carga en la siguiente sesión.

```bash
git clone https://github.com/alexccastilho/humanizer-pt-br.git
cp -r humanizer-pt-br/skills/humanizer-pt-br ~/.claude/skills/
```

### claude.ai

1. Descarga `humanizer-pt-br.zip` de la [última versión](https://github.com/alexccastilho/humanizer-pt-br/releases/latest).
2. Comprueba que la ejecución de código esté activada en tu cuenta (las skills dependen de ella).
3. En [Customize > Skills](https://claude.ai/customize/skills), sube el ZIP sin descomprimirlo.

Si ya hay una versión anterior con el mismo nombre, reemplázala por la nueva. Las skills de claude.ai y de Claude Code no se sincronizan entre sí.

Para generar el ZIP a partir del código: `python scripts/build_zip.py` (salida en `dist/`).

## Cómo usar

1. [Instala la skill](#instalación) y abre una sesión nueva.
2. Pídelo con tus palabras y pega el texto. No hace falta mencionar el nombre de la skill.
3. Copia la respuesta: trae solo el texto reescrito. Si al final aparece la línea `Falta fonte:` ("falta la fuente"), ese fragmento cita a "expertos" o "estudios" sin decir cuáles. Añade la fuente o quita la afirmación.

La skill se activa sola cuando pides humanizar un texto, quitarle el aire de IA, hacerlo más natural o adaptarlo a un canal. También reconoce quejas como "parece ChatGPT", "tá muito formal" (está muy formal) o "não tá com a minha cara" (no suena a mí).

### Ejemplos de pedido

| Quieres | Escribe | Significado |
|---|---|---|
| Reescribir un texto | `Humaniza esse texto: <texto>` | Humaniza este texto |
| Adaptarlo a un canal | `Humaniza esse post pro LinkedIn: <texto>` | Humaniza esta publicación para LinkedIn |
| Cambiar el tono | `[FORMAL] Humaniza este e-mail: <texto>` | Humaniza este correo, en tono formal |
| Solo saber qué suena a IA, sin reescribir | `O que tem de IA neste texto? <texto>` | ¿Qué suena a IA en este texto? |
| Ver los patrones encontrados y el texto reescrito | `[DEBUG] Humaniza: <texto>` | Humaniza y lista antes los patrones |
| Editar un archivo (Claude Code) | `Humaniza o arquivo docs/post.md` | Humaniza el archivo docs/post.md |

En Claude Code, el archivo se edita directamente. Guarda una copia o usa Git si quieres comparar después.

### Si no se activa

Llámala por su nombre. En Claude Code, escribe `/humanizer-pt-br:humanizer-pt-br` (plugin) o `/humanizer-pt-br` (instalación manual), seguido del texto. En claude.ai, escribe "usa la skill humanizer-pt-br" en el pedido y comprueba que esté activada en Customize > Skills.

### Etiquetas de control

| Etiqueta | Efecto |
|---|---|
| `[CASUAL]` | Tono amigable, frases cortas, ligera informalidad |
| `[FORMAL]` | Profesional, sin opinión ni jerga |
| `[OPINION]` | Añade una reacción o valoración sobre hechos ya presentes, sin inventar experiencia personal |
| `[CANAL: LinkedIn]` | Adapta al canal indicado |
| `[DEBUG]` | Lista los patrones de IA encontrados antes del texto |
| `[ESTRUTURA]` | Mantiene la estructura original, sin convertir listas en prosa |
| `[TRAVESSAO: OK]` | Mantiene las rayas que ya estaban en el original, sin crear ninguna nueva |

Escribe las etiquetas tal como aparecen. Se pueden combinar. Un pedido en lenguaje común vale como la etiqueta correspondiente ("deixa mais informal", hazlo más informal, equivale a `[CASUAL]`).

## Resultado medido

Benchmark de la v3.0.0 en el conjunto de reserva: 68 casos (textos generados por Claude Haiku, Sonnet y Opus, más casos difíciles escritos a mano), 2 rondas, Claude Sonnet como modelo probado y Claude Opus como juez ciego. Detalles en [`evals/`](evals/README.md) y números completos en [`evals/results/3.0.0/holdout.md`](evals/results/3.0.0/holdout.md) (ambos en portugués).

| | Sin skill | Prompt de 2 líneas | Skill v3.0.0 |
|---|---|---|---|
| Veces en que el juez prefirió la alternativa a la skill | 9% | 38% | - |
| Respuestas con comentario antes o después del texto | 38 de 134 | 0 | 0 |
| Fragmentos protegidos alterados (cita, código, URL, marca) | 6 | 2 | 0 |
| Errores de fidelidad por respuesta (juez) | 2,19 | 1,00 | 0,78 |
| Tamaño de la salida respecto al original (mediana) | 116% | 86% | 74% |
| Costo medio por pedido (US$) | 0,028 | 0,027 | 0,046 |

La skill se activó sola en 130 de 136 pedidos. Cuesta más porque Claude tiene que cargarla antes de responder.

## Actualizar desde la v2

Cambió el nombre del plugin, de la skill y del marketplace. En Claude Code:

```
/plugin uninstall humanizer-token-optimizer-pt-br@alexccastilho-skills
/plugin marketplace add alexccastilho/humanizer-pt-br
/plugin install humanizer-pt-br@alexccastilho-humanizer
```

Es posible que otro plugin del mismo autor use el marketplace antiguo, `alexccastilho-skills`; quítalo solo si no es así. En claude.ai, borra la skill antigua en Customize > Skills y sube el ZIP nuevo.

## Límites

La skill reduce las marcas de escritura de IA. No garantiza ninguna puntuación en detectores ni promete un texto "indetectable". Tampoco sirve para código, traducción, corrección solo gramatical ni eliminación de marcas de agua o metadatos.

## Estructura del repositorio

```
.claude-plugin/
  marketplace.json      catálogo para /plugin marketplace add
  plugin.json           manifiesto del plugin
skills/
  humanizer-pt-br/
    SKILL.md            la skill
README.md               documentación en portugués
README.en.md            documentación en inglés
README.es.md            documentación en español
docs/
  ANALISE.md            análisis que dio origen a la v2.0.0
evals/                  benchmark, verificador determinístico y resultados por versión
tests/                  pruebas ejecutadas en el CI
scripts/
  build_zip.py          genera el ZIP para claude.ai
```

## Versiones

Consulta el [CHANGELOG](CHANGELOG.md) (en portugués).

## Autor

**Alex Camacho Castilho** ([@alexccastilho](https://github.com/alexccastilho))

## Licencia

[MIT](LICENSE) © 2026 Alex Camacho Castilho
