# Bible Reader App

Read a Bible passage one word at a time in a fixed spot using rapid serial visual presentation (RSVP). Keep the current verse reference visible so readers can pause to read the full verse, replay it, or open it in Logos.

# Prototype scope

Build a standalone static web app. Start with John chapters 1–3 from the World English Bible Classic, which is in the public domain. This gives the prototype multiple chapters to navigate and includes John 3:16 for checking the Logos handoff. Bundle the text with the app. [World English Bible Classic source](https://ebible.org/details.php?id=eng-web)

# Reader controls

| Control | Behaviour |
| - | - |
| Chapter and starting verse | Load the chosen chapter and show the first word of the selected verse. Start paused. Changing either selection stops playback. |
| Speed | Default to 250 words per minute. Allow 100–600 WPM in steps of 25. Speed changes apply to the next word during playback. |
| Play and Pause | Play starts from the displayed word. Pause freezes that word and reveals the full current verse. Resume gives that word a full interval before advancing. |
| Replay verse | Jump to the first word of the current verse and start playing at the selected speed. |
| Open current verse in Logos | Pause playback and open a link for the verse that was visible when the reader activated it. Preserve the reading position on return. |

# Chapter and verse data

Store each book with a stable ID, display name, and verified Logos abbreviation. Store chapters by number, each with an ordered array of verse records containing the verse number and full text. Keep verse numbers as explicit values so references stay correct even if a source skips a number.

When a chapter loads, split each verse into display words and preserve punctuation attached to those words. Each word carries its verse index. Record the first word position for every verse. The current word then determines the visible reference, the full verse shown on pause, the replay target, and the Logos link.

# Timing and passage boundaries

Use `60,000 / WPM` milliseconds per word. At 250 WPM, each word gets 240 ms. Start with a constant interval so the speed setting is easy to verify. A later iteration can add optional punctuation pauses.

Schedule one word advance at a time. Cancel pending advances on pause, replay, or passage change. Update the reference as soon as the first word of the next verse appears. At the end of the chapter, stop after the final word, retain the final verse reference, and offer **Next chapter** when available. Let the reader start that chapter explicitly.

# Logos handoff

Build a version-independent `ref.ly` link from the current word’s book, chapter, and verse. For John 3:16, use `https://ref.ly/Jn3.16`. The link identifies the passage without specifying a Bible edition. [Logos Links Guide](https://support.logos.com/hc/en-us/articles/46165718176397-Logos-Links-Guide)

# Acceptance checks

- Select John 3:16 and confirm playback starts at its first word with the matching reference.

- Pause mid-verse. Confirm the word stays fixed, the full verse appears, and resume continues from that position.

- Change speed during playback. Confirm the next word uses the new interval and no words are skipped.

- Cross a verse boundary. Confirm the reference changes with the first word and **Replay verse** returns to that verse’s first word.

- Open John 3:16 in Logos. Confirm the link targets that verse and the reader stays paused at the same word when you return.

- Let a chapter finish. Confirm playback stops on the final word and choosing the next chapter loads its first verse in a paused state.
