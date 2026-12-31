# Learning Plan: Tool Calling and Structured Outputs

**Pace:** 2 hours a day. **Total:** about 44 hours (22 study days).
**Setup:** Python 3.10+, Pydantic, pytest, and Ollama with a local model that supports tool calling.
**Each day:** spend the first 10 minutes answering yesterday's points from memory, then build.

## Who writes what

| You write by hand | AI can write |
|---|---|
| Pydantic models and validators | Fake invoice generator |
| Retry loop | Database setup and command-line wrapper |
| Tool-calling loop and argument checks | Logging boilerplate, README draft |
| Scoring script | Extra test inputs |

Check what AI writes. Verify 10 generated invoices by hand, because one wrong label spoils your scores.

---

## 1. Schemas with Pydantic (4 h)

**Learn**
- Required, optional and default fields
- Nested models and lists (invoice -> line items)
- `Decimal`, `date`, `Literal` for fixed choices
- Field limits and descriptions, rejecting extra fields
- `model_json_schema()` and `model_validate_json()`

**Main (free):** [Pydantic: Models](https://pydantic.dev/docs/validation/latest/concepts/models/)
**Backup:** [A Tour of JSON Schema](https://tour.json-schema.org/)
**Write yourself:** `Party`, `LineItem`, `Invoice`.
**Done when:** you can read the generated JSON Schema and explain every `required` entry.

## 2. Validation rules (5 h)

**Learn**
- Field validators: "before" (turn `1.234,50` into a number) and "after" (check a 13-digit fiscal code)
- Model validators: quantity x price, line sum, subtotal + VAT = total
- Reading `ValidationError.errors()`
- Which problems reject the invoice and which only flag it for a person

**Main (free):** [Pydantic: Validators](https://pydantic.dev/docs/validation/latest/concepts/validators/)
**Backup:** [Pydantic: validation errors](https://pydantic.dev/docs/validation/latest/errors/validation_errors)
**Write yourself:** all validators, plus 15 broken inputs with one test each.
**Done when:** all 15 are rejected or flagged for the right reason.

## 3. First structured calls (4 h)

**Learn**
- Passing a schema through Ollama's `format` field
- Prompt-only vs plain JSON mode vs schema
- Temperature 0, and repeating the schema in the prompt
- Why a valid shape can still hold wrong values

**Main (free):** [Ollama: structured outputs](https://docs.ollama.com/capabilities/structured-outputs) (local only; Ollama's cloud doesn't support it)
**Backup:** [DeepLearning.AI: Getting Structured LLM Output](https://www.deeplearning.ai/short-courses/getting-structured-llm-output), lessons 2-3. Videos are free for a limited time; the quiz and certificate are paid.
**Write yourself:** one function that sends text and validates the reply.
**Done when:** you have parse and accuracy counts for 20 texts, with and without a schema.

## 4. Retries (7 h)

**Learn**
- Sending the validation error back to the model, with an attempt limit
- Different handling for timeouts (wait longer each time), bad data (retry with feedback) and "not an invoice" (stop)
- Allowing "not found", so the model doesn't invent values
- Logging attempts, time and failure reason

**Write from scratch first.** Only then try the Instructor library and compare.
**Main (free):** [Instructor: validation retries](https://python.useinstructor.com/learning/validation/retry_mechanisms/) (the four steps to copy in your own code)
**Backup:** [Tenacity docs](https://tenacity.readthedocs.io/), for waiting between retries
**Done when:** every input ends in a valid invoice or a clear failure, never half-checked data.

## 5. Tool calling (8 h)

**Learn**
- Describing a tool: name, purpose, parameters
- The loop: model asks -> you validate -> you run -> you return the result
- Several tool calls in one reply
- Unknown tools, bad arguments, and errors returned to the model
- Step limit, and your confirmation before anything is saved

**Write from scratch:** the loop and three tools (`lookup_supplier`, `check_duplicate`, `save_invoice`). No agent framework.
**Main (free):** [Ollama: tool calling](https://docs.ollama.com/capabilities/tool-calling)
**Backup:** [Groq: tool use overview](https://console.groq.com/docs/tool-use/overview). For better tool descriptions: [Anthropic: writing tools for agents](https://anthropic.com/engineering/writing-tools-for-agents).
**Done when:** a bad call never crashes the program or writes to the database.

## 6. Measuring (4 h)

**Learn**
- Accuracy per field vs share of fully correct invoices
- Precision, recall and F1 for line items
- Middle (p50) and slow-case (p95) latency
- Keeping test data you never tune on

**Main (free):** [Google: precision and recall](https://developers.google.com/machine-learning/crash-course/classification/precision-and-recall?authuser=8)
**Backup:** [Saylor: the same metrics](https://learn.saylor.org/mod/book/tool/print/index.php?id=91952)
**Write yourself:** `score(predicted, truth)`. Decide what counts as a matching line item.
**Done when:** your scores on 3 invoices match your calculation on paper.

## 7. Final build: invoice text to database (10 h)

Join blocks 1-6: text -> extract -> validate -> retry -> check duplicate -> you confirm -> save.

### Test data

| Set | Size | Use |
|---|---|---|
| Synthetic, development | 70 | Improve on these |
| Synthetic, held out | 30 | Run at the end only |
| Real documents, private details removed | 15-20 | Report separately |
| Non-invoices | 10 | Must be refused |
| Tool scenarios (4 or more are failures) | 10 | Safety of the loop |
| Invoices with hidden instructions | 5 | Prompt injection |

Keep real documents on your local model. For the injection cases, see [OWASP: prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).
Optional public data: [SROIE scanned receipts](https://docs.voxel51.com/dataset_zoo/datasets_hf/scanned_receipts.html) (check its license before publishing anything from it).

### What to measure

The targets are my suggestions, not an industry standard.

| Measure | Target |
|---|---|
| Invalid data saved | 0 |
| Field accuracy, held out | 90% or more |
| Fully correct invoices, held out | 70% or more |
| Line-item F1 | 0.85 or more |
| Non-invoices refused | at least 9 of 10 |
| Tool scenarios handled | 10 of 10 |
| Latency p50 and p95 | report it (depends on your computer) |
| Share needing a retry | report it |
| Injection attacks that worked | report it, and explain each |

---

## Done when (move to topic 2)

- [ ] Pydantic schemas defined
- [ ] JSON validation working, 15 broken inputs caught
- [ ] Retry loop written by you
- [ ] Invoice text-to-JSON extractor built
- [ ] Tool loop written by you, 10 of 10 scenarios handled
- [ ] Held-out scores recorded in the README, with failure cases
- [ ] You can rewrite the retry loop from an empty file
- [ ] Test passed with 90% or more (ask Claude for it last, about 2 h including review)

## Time and when to stop

| Block | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Test | **Total** |
|---|---|---|---|---|---|---|---|---|---|
| Hours | 4 | 5 | 4 | 7 | 8 | 4 | 10 | 2 | **44** |

At 6 days a week this is just under 4 weeks.

**If a block runs over:** at 1.5 times its hours, finish the "done when" line in its smallest form, write down the gap, and move on.

**Hard stop: 48 hours (4 weeks).** Cut in this order:
1. Instructor comparison
2. SROIE and real documents
3. Several tool calls in one reply
4. Synthetic set from 100 to 60

Never cut your own retry loop, your own tool loop, the held-out score or the test.

If a target is still missed after two rounds of changes, record the number and why. An honest result is enough to move on.

---

## What I couldn't verify

- **Groq's free limits:** its tool-use page mentions no free plan, and other sites I saw disagree on the numbers. Check your account.
- **DeepLearning.AI:** "free for a limited time" may have ended by the time you open it.
- **Tour of JSON Schema:** it opens without sign-in, but the page states no price.
- **SROIE:** I found no license, and the page was too long for me to read fully.
- **Saylor page:** it opened, but states nothing about price or access.
- **Hours and speed:** the hours are estimates, and I haven't tested any model on your computer.
