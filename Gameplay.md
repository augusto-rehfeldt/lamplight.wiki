# Gameplay

Your **journal** always shows the next objective and a hint. Walking, talking and
practising never cost anything and never move the calendar.

## The loop of an era

1. **Meet the custodian.** Walk up to them and press E.
2. **Study the featured note** at the library shelf.
3. **Check your understanding.** Answer the note's two questions.
4. **Explore.** Go through the square to the print shop and the garden.
5. **Join the reading circle** and discuss a studied work with the era's thinker.
6. **Write a learning note.** Save at least 45 words that cite a studied note with its `[B…]` marker.
7. **Publish an article** at the print shop to fulfil the era's commission.
8. **Inspect the time recorder**, then **calibrate** it by answering the era's evidence question.
9. **Cross.** Pay the era's requirements and jump fifty years ahead.

## Study notes and learning checks

![Learning check](https://raw.githubusercontent.com/augusto-rehfeldt/lamplight/main/docs/screenshots/learning-1280.png)

Studying a note for the first time gives **+1 knowledge** and uses a day. Rereading is
always free, but it doesn't give knowledge again. Each note has **two questions**, asked
one at a time. The service decides which question comes next, so the game client can't
skip ahead.

- A **wrong answer** explains the idea and costs nothing. You can retry freely.
- Answering both questions **masters** the note, which gives **+1 prestige** and
  **+1 paper**. You only get this once, so repeated attempts can't farm rewards.
- Notes you have mastered come back later as practice questions.

There are fourteen notes with twenty-eight questions written for the game.

## The reading circle

In the garden you can discuss the era's thinker's work using three prompts: **What is the
central claim? What evidence supports it? What is the strongest objection?** The AI only
receives study notes you have studied and that exist in this era. Its job is to ask
*you* questions, not to grade your reasoning. These conversations are labelled as
educational fiction.

![Debating Galileo](https://raw.githubusercontent.com/augusto-rehfeldt/lamplight/main/docs/screenshots/debate-1280.png)

## Writing

You can write in three ways:

- **Manually**, in the editor, which accepts Markdown and saves locally.
- **With the five-step workshop** at your laptop or the writing desk. See [[The Writing Workshop]].
- **From quick drafts**: study notes, an article or a letter, which you then review and edit.

To cite a source, use its marker: `[B1]` for the first note, `[B2]` for the second, and so on.
Letters you receive carry an `[L…]` marker.

## Commissions and publishing

Every era offers one paid commission at the print shop. To publish, your manuscript has to:

- reach the era's **word count** and use at least 45 distinct words;
- cite enough **studied sources** available in this era, including at least one work
  that is **new in this era**, each with its `[B…]` marker;
- from 1680 on, respond to a **delivered letter** from this era and include its `[L…]` marker;
- be one you haven't been paid for before. Resubmitting the same text is refused.

Publishing uses the commission's paper and two days, and pays coins and prestige. The
check covers length, sources and duplicates. **It does not grade literary quality or
accuracy.**

## Letters

![Computer correspondence](https://raw.githubusercontent.com/augusto-rehfeldt/lamplight/main/docs/screenshots/correspondence-1280.png)

You can write to any thinker who is active in the current era, as long as you have
studied their work. Choose a focus (**evidence**, **counterargument** or **method**) and
write between 20 and 3,000 characters. Postage costs *4 + era* coins and 1 paper. Replies
take a few in-game days, and fewer in later eras. You can reply to a delivered letter,
and at most three letters can be in transit at once. Collect all letters in transit
before you jump.

Your laptop can also run a live **AI correspondence** with a studied thinker. It is
labelled as educational fiction and meant to be checked against your sources.

## The economy

| Resource | How you earn it | How you spend it |
|---|---|---|
| Coins | Copyist shifts (*12 + 3 × era*, 1 day), commissions | Postage, crossing |
| Paper | Copyist shifts (+1), mastering a note (+1) | Postage, printing, crossing |
| Prestige | Commissions, mastering notes | Required to cross |
| Knowledge | First study of each note | Required to cross |

An action that fails never spends part of its cost. You start with 24 coins and 8 paper.
Exact figures for each era are on [[Eras and Thinkers]].

## The time recorder

Your repair kit is under the library window. Each era ends with a **trial**: a question
about evidence that draws on the featured note. For example, what separates a real
signal from a flaw in the instrument? What can a furnace reveal, and what can it hide?

<details><summary>Trial answers (spoilers)</summary>

- **1630**: One telescope drawing matches your memory. Another differs. Which signal can anchor the compass? *Compare observations across several nights.* One sighting may be an instrument flaw. Look for a repeatable pattern.
- **1680**: The furnace separates a sample. Has it revealed the original ingredients? *Not necessarily: heat may have changed it.* Boyle asks whether fire transforms a substance rather than merely separating it.
- **1730**: A prism splits the compass beam. How can you test whether the colours were already present? *Test a separated ray through another prism.* Newton's arrangement tests a separated ray, not just the impressive display.
- **1780**: A distant reader reports a different electrical effect. What belongs in your letter? *Apparatus, conditions, and failed trials.* Comparable procedures let distant investigators distinguish disagreement from different conditions.
- **1830**: The archive blames its creator for a failed experiment. Whose account should you preserve? *Both the creator's and the excluded being's.* Frankenstein's competing narratives change the question of responsibility.
- **1880**: Your theory fits most observations, but the archive contains exceptions. What do you record? *Include difficult cases and gaps in the record.* A reliable argument preserves what the evidence still cannot establish.
- **1930**: Two distant clocks disagree about your departure. What must the final anchor specify? *A frame of reference and a clock-comparison procedure.* A judgment of simultaneity needs clocks, signals and a specified frame of reference.

</details>

To cross, you need all of these: mastery of the featured note, a discussion in the
reading circle, a filed learning note, a calibrated recorder, the era's resources, and no
workshop still in progress.
