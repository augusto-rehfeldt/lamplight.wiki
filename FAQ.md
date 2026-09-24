# FAQ

**Can I play without an AI?**
The native Godot game needs a qualified model for its conversations and reviews. A free
local model through Ollama works if your computer can run one. The campaign in the
[[Browser Edition]] can be played with no key and no network.

**Why did my model fail the benchmark?**
Look at the list of failed checks. The usual causes are invented quotations, missing
`[B…]` markers, or mentioning events after the current era. Failures from rate limits,
authentication or the network don't mean the model is weak. Retry them.

**Why is only one thinker in the garden?**
Thinkers appear only while they are alive and after their work is published. In 1630
that means Galileo alone. See [[Eras and Thinkers]].

**I can't discuss or write to a thinker.**
Study their work at the library shelf first.

**My article was rejected.**
Check the word count and the 45 distinct words, the `[B…]` markers for every source
you selected, that at least one source is new in this era, and (from 1680 on) the
`[L…]` marker of a delivered letter. You can't be paid twice for the same text.

**Is anything I write published or uploaded?**
No. Everything stays under `output/` on your computer. Text only goes to your AI
provider when you ask for a review, a reply or a draft.

**Are the historical conversations accurate?**
They are **educational fiction**. The prompts are limited to period sources, but no
filter catches every anachronism, so check claims against the study notes and the
linked references.

**Does "AI usage" show what I owe my provider?**
No. It shows local counts and estimates, not your account balance.

**Where are my saves, and are they safe?**
`output/lamplight-native/library.json` holds the saves, with a `.bak` copy, and each
write is atomic. Tests and captures always use temporary folders.

**Known limits of this build.**
The village is four fixed-camera maps, not a scrolling world. Thinkers share a single
visitor sprite in the world, and the walking animations are front-facing. Saves from
the browser edition are not yet migrated to the native game. There is no installer
yet: you run the game from the source.

**License?**
Code, text and generated art are dedicated to the public domain under CC0 1.0. The
Pixelify Sans font uses the SIL OFL, and *Mystical Piano* by Indieteur is CC0.
