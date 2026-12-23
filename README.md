# Sūtra Pāṭha · Patañjali Sūtra Trainer

**[Open the live demo](https://aggredicus.github.io/Patanjali-Sutra-Trainer/)** · [Download the HTML](https://github.com/Aggredicus/Patanjali-Sutra-Trainer/raw/refs/heads/main/index.html) · [Report a correction](https://github.com/Aggredicus/Patanjali-Sutra-Trainer/issues/new)

Learn Patañjali’s Yoga Sūtras one line at a time. Read the Sanskrit in Devanāgarī and IAST, follow a human recitation, then try the same passage from memory. All 195 sūtras have an English translation and a place in the practice sequence.

No account, microphone, recording, or scoring. Your practice stays in your browser.

![Sūtra 1.2 in Listen and echo mode, with the current syllable cit highlighted under the recorded pitch and the next syllables approaching from the right.](docs/practice.png)

## Your first practice

1. Open **Today** and choose **Prepare 1.1–1.3** on your first visit. Press **Play**.
2. Listen to the **Word chant**. Follow the gold marker and look one syllable ahead. On **Your turn**, repeat the line during the silent interval.
3. Tap a moving syllable to hear a difficult word again. Try **0.75×** for a consonant cluster, then return to **1.0×**.
4. Switch to **Flowing recitation** to hear how adjacent sounds join. When the line feels familiar, choose **Recall by heart** to hide the words during your turn.

On a phone, open the menu at the upper left to browse chapters. Search by number, Sanskrit, or English. Try `2.46`, `citta`, or `stillness`. Bookmark the lines you want to revisit, then select **Saved sūtras** as your practice range.

## Practice your way

| Mode | What happens |
| --- | --- |
| Chant along | The recorded voice and moving syllables play together. |
| Listen & echo | Each recording is followed by a silent turn of the same length with the cues still visible. |
| Recall by heart | The words disappear on your turn. Reveal them whenever you need a prompt. |
| Silent cues | Follow the timing and pitch without playing audio. |

Repeat one line, choose a passage across chapter boundaries, or play a complete chapter. The **Today** view counts distinct lines completed and shows the last seven days of practice.

## Reading the text

| Chapter | Theme | Sūtras |
| --- | --- | ---: |
| I · Samādhi Pāda | Absorption | 51 |
| II · Sādhana Pāda | Practice | 55 |
| III · Vibhūti Pāda | Powers | 55 |
| IV · Kaivalya Pāda | Independence | 34 |

The main line shows the joined Sanskrit. **Chant text & pronunciation** shows the wording used for rehearsal. For example, the slow chant separates *yoga* and *anuśāsanam* in 1.1. The joined text reads *yogānuśāsanam*.

Some editions count 196 sūtras. The additional sentence after 3.21 appears in the translation notes as a text-only variant. The trainer also keeps the two parts of Sadvidya’s 1.30 together so later lines stay aligned with the base edition.

### Translation and review

The English study translation was drafted directly from Sanskrit with AI assistance, then checked against other readings. **Translation & source notes** gives corresponding verse numbers, selected textual differences, and the first draft wherever the English changed. The edition includes 25 revisions and 54 editorial notes. Independent Sanskrit review is welcome.

- **Sanskrit** — GRETIL’s [Āgāśe edition entered by Philipp A. Maas](https://gretil.sub.uni-goettingen.de/gretil/corpustei/transformations/html/sa_pataJjali-yogasUtra.htm) and [Ashok Aklujkar’s transcription](https://gretil.sub.uni-goettingen.de/gretil/corpustei/transformations/html/sa_pataJjali-yogasUtra-alt.htm).
- **Comparisons** — [Swami Vivekananda](https://en.wikisource.org/wiki/The_Complete_Works_of_Swami_Vivekananda/Volume_1/Raja-Yoga/Patanjali%27s_Yoga_Aphorisms_-_Concentration%3A_Its_Spiritual_Uses), [Swami Jnaneshvara Bharati](https://www.lakshminarayanlenasia.com/articles/yogasutrasinterpretive.pdf), and selected commentaries linked in **Guide & sources**.

### Voice and timing

The player streams the [Sadvidya Foundation word chant](https://sadvidyafoundation.org/jivana-yoga/yoga-sutra-chanting/) and [Subhash Mittal’s flowing recitation](https://yogasutrastudy.info/ysp-audio/). The guide also includes two group practice recordings from the [Centre for Yoga Studies](https://yogastudies.org/cys-journal/yoga-sutra-chanting-pdf-and-sound-file-resources/).

These are documented teaching performances. No original melody is attributed to Patañjali. Pitch and syllable boundaries are estimates derived from each recording. Follow the voice when the display and the sound differ.

## Run locally

Download [index.html](index.html) and open it in a current browser. The text, fonts, timing data, and player are in that one file. There is no build step.

- **Offline** — Reading, search, and silent practice work without a connection. For local audio, open **Guide & sources → Select local MP3s** and choose matching recordings with their original filenames, such as `YS-L1-C1-1.mp3` or `sutra1-01.mp3`. Local selections last for the session.
- **Online** — Streaming contacts the recording publishers. If a track is unavailable, try the other voice or silent cues.
- **Storage** — The browser stores your place, preferences, bookmarks, and practice days locally when storage is available. The hosted demo and a downloaded copy may keep separate histories.

## Contributing and credits

For a correction, [open an issue](https://github.com/Aggredicus/Patanjali-Sutra-Trainer/issues/new) with the sūtra number, the wording or timestamp, the selected recording, and a source for the proposed change.

The syllable preparation adapts [CHIMERA’s Sanskrit frontend](https://github.com/Aggredicus/chimera-vocal-synth). The moving cues draw on [Svara Beat](https://github.com/Aggredicus/Svara-Beat).

The software is covered by the repository’s [GNU GPL v3](LICENSE). The Sanskrit text adaptation and English study translation carry [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) terms. Audio rights remain with the publishers. The recordings are streamed separately. Font and third-party software notices are included in **Guide & sources**.
