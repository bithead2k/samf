---
title: Create a card pack
---

# Create a local card pack

A String Around My Finger pack is ordinary Markdown. A human or an AI can write
it, and the application imports it as untrusted personal content. Import checks
file safety and format—it does not establish that an answer is true.

## Minimal text pack

Create a directory containing `pack.md`:

```markdown
# Example Pack

- Pack ID: `personal.example-pack`
- Version: `1`
- Schema: `1`
- Distribution: `private`
- Locale: `en-US`
- Description: `A short description.`
- Answer modes: `multiple-choice`, `typed-exact`
- Answer type: `text`
- Order: `shuffle`
- Network required: `no`

## First card

- Card ID: `first-card`
- Prompt: `What is the question?`
- Answer: `The answer`
- Aliases: `An accepted alternative`, `Another accepted alternative`
- Choice A: `The answer`
- Choice B: `A plausible wrong answer`
- Choice C: `Another plausible wrong answer`
- Choice D: `A final plausible wrong answer`
```

Every pack needs a stable, unique `Pack ID`; every card needs a stable `Card
ID`. Never renumber an existing identity merely because cards were reordered.
Later pack versions use the same IDs so learning history remains attached to the
same facts.

`Distribution` must be `private` for a personal pack. Changing that word does
not publish a pack or establish permission to share its contents.

## Header fields

- `Version` is a positive integer increased when the pack changes.
- `Schema` is currently `1`.
- `Locale` is a language and region such as `en-US`.
- `Answer modes` may contain `multiple-choice`, `typed-exact`, and
  `local-exact-speech`.
- `Answer type` is `text` or `integer`. Use `integer` only when every canonical
  answer is a base-10 integer.
- `Order` is `pack`, `shuffle`, or `random`.
  - `pack` preserves authored order.
  - `shuffle` creates one device-specific order at first opening and keeps it.
  - `random` also creates that first-opening order, then randomly orders only
    the cards already selected for the current repetition round.
- `Network required` is `no` for current personal packs.

## Card fields

- `Card ID` is stable and unique inside the pack.
- `Prompt` is the question shown to the learner.
- `Answer` is the canonical exact answer.
- `Aliases` are comma-separated alternative answers that mean the same thing.
- `Choice A` through `Choice D` are optional explicit multiple-choice answers.
- `Source` may link to the authoritative source used to verify the card.
- `Rights` may record why an included asset may be used; it is a claim by the
  pack author, not a license granted by the application.

Answers are compared without case, repeated whitespace, or ordinary
punctuation differences. List semantic alternatives explicitly as aliases.

## Images

A self-contained visual pack uses this layout:

```text
my-pack/
  pack.md
  assets/
    example.jpg
```

Reference the local image above its card fields:

```markdown
## Example image card

![Description of the image](assets/example.jpg)

- Card ID: `example-image`
- Prompt: `Identify this item.`
- Answer: `Example`
```

JPEG, PNG, and WebP images are supported. Remote images, absolute paths, parent
directory traversal, executables, unreferenced files, and unsupported media are
rejected. The transfer archive is limited to 256 KiB compressed and 2 MiB
expanded.

Only include material you have authority to possess and use. Typing or asking
an AI to transform copyrighted material does not automatically create sharing
or publication rights.

## Prompt for an AI assistant

Supply the source material yourself and adapt this prompt:

> Create a String Around My Finger personal fact pack from the source material
> I provide. Output only one complete `pack.md` Markdown document using Schema
> 1 and `Distribution: private`. Give the pack and every card stable descriptive
> IDs. Preserve the source edition in the description. Use exact canonical
> answers and list only genuine equivalent answers as aliases. Add four choices
> only when the source supports plausible distractors. Do not invent missing
> values or silently resolve ambiguity; instead omit an unsupported card and
> list every omission after the Markdown in HTML comments. Use `Order: pack`
> only when the source has a meaningful progression, otherwise use `shuffle`.
> Do not include remote media or claim redistribution rights. I will verify
> every generated card against the authoritative source before importing it.

AI output can be confidently formatted and confidently wrong. The person
importing a private pack is responsible for reviewing its facts, calculations,
currency, suitability, legality, and rights. Safety-related packs are memory
aids, not professional advice, certification, operating guidance, or emergency
decision support.
