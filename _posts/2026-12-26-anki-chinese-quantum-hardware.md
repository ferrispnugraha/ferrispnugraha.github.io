---
layout: post
title: "Learning Chinese quantum hardware vocabulary with Anki"
date: 2026-12-26 12:00:00
description: A step-by-step guide to turning a Chinese quantum-hardware vocabulary CSV into an Anki deck, from installing Anki to building a custom Hanzi/Pinyin/English/Category note type.
tags: anki chinese quantum-computing tooling
categories: tooling
---

> **TL;DR** Start with the [vocabulary CSV]({% link assets/csv/quantum_chinese.csv %}), install Anki, create a `quantum_chinese` deck with a custom `chinese_format` note type (`Hanzi`, `Pinyin`, `English`, `Category`), and import the [Anki-ready CSV]({% link assets/csv/quantum_chinese_anki.csv %}). Anki's spaced repetition then handles the rest.

Quantum computing hardware has a very specific vocabulary: qubits, transmons, Josephson junctions, readout resonators, coherence times, and error-correction codes. In the lab I often communicate in Chinese with some of my labmates and technicians, so I keep a running glossary of the terms I need to recognize and use.

This post walks through how I turn that glossary into flashcards. I start with the CSV file, then install Anki, create a custom note type and card template, and finally import the words as a deck.

## 1. Start with the CSV

The vocabulary lives in a plain UTF-8 CSV file. You can download it in two forms:

- [quantum_chinese.csv]({% link assets/csv/quantum_chinese.csv %}) — the raw table with all six columns, meant for editing in a spreadsheet.
- [quantum_chinese_anki.csv]({% link assets/csv/quantum_chinese_anki.csv %}) — the import-ready copy with only the four flashcard columns and Anki file headers.

The raw file looks like this:

```csv
hanzi,pinyin,english,category,study_type,variants
约瑟夫森结,yuēsèfūsēn jié,Josephson junction,Hardware,production,
传输子,chuánshūzǐ,Transmon,Hardware,production,transmon
磁通子,cítōngzǐ,Fluxonium,Hardware,production,fluxonium
磁通量子比特,cítōng liàngzǐ bǐtè,Flux qubit,Hardware,production,
高维量子比特,gāowéi liàngzǐ bǐtè,High-dimensional qubit (qudit),Hardware,production,
稀释制冷机,xīshì zhìlěngjī,Dilution refrigerator,Hardware,production,
```

The columns are:

| Column | Meaning | On the flashcard? |
| --- | --- | --- |
| `hanzi` | Chinese characters | Yes — front of the card |
| `pinyin` | Pronunciation with tone marks | Yes — back |
| `english` | English meaning | Yes — back |
| `category` | Topic group (`Hardware`, `Control_Readout`, `QEC`, `Fabrication`, `Proposals_Funding`) | Yes — back |
| `study_type` | My own label for production vs. recognition vocabulary | No — reference only |
| `variants` | Alternate forms, such as `transmon` for `传输子` | No — reference only |

Only the first four columns become flashcards. The `study_type` and `variants` columns are notes for my own review and are left out of the import copy. The downloadable starter table has 32 entries; my full deck currently has 105.

## 2. Install Anki

Download Anki from [apps.ankiweb.net](https://apps.ankiweb.net/). On Windows and macOS this is a regular installer. On Linux you can use the download from the Anki site, your distribution's package manager, or Flathub:

```bash
flatpak install flathub net.ankiweb.Anki
```

Launch Anki, choose your language if prompted, and create or open a profile. If you want to review cards on a phone as well, create a free AnkiWeb account and sync; the desktop app is where we set up the deck and import the CSV.

## 3. Create the deck

Click **Create Deck** at the bottom of the main window and name it `quantum_chinese`.

In Anki, a **deck** is just the container that controls how cards are grouped and scheduled. What a card actually looks like is defined by its **note type**, which we build next.

<figure style="text-align: center;">
  <img src="/assets/img/blog/anki-quantum-chinese/deck-overview.png"
       alt="Anki main window showing the quantum_chinese deck with New, Learn, and Due counts and the Create Deck and Import File buttons."
       style="width: 75%; max-width: 560px;">
  <figcaption style="font-size: 0.9em;">
    Fig. 1. The <code>quantum_chinese</code> deck in Anki's main window. The New, Learn, and Due columns show the study queue.
  </figcaption>
</figure>

## 4. Create a custom note type

The built-in Basic note type only has two fields, which is not enough for characters, pronunciation, meaning, and category. Go to **Tools → Manage Note Types → Add**, choose **Basic**, and name the new note type `chinese_format`.

<figure style="text-align: center;">
  <img src="/assets/img/blog/anki-quantum-chinese/note-types.png"
       alt="Anki Note Types dialog with the chinese_format note type selected, showing 105 notes."
       style="width: 75%; max-width: 450px;">
  <figcaption style="font-size: 0.9em;">
    Fig. 2. The custom <code>chinese_format</code> note type in Anki's Note Types dialog (shown with the full 105-note deck).
  </figcaption>
</figure>

## 5. Add the four fields

With `chinese_format` selected, click **Fields**. Rename the first field to `Hanzi` and the second to `Pinyin`, then add two more fields: `English` and `Category`. The final order should be:

1. `Hanzi`
2. `Pinyin`
3. `English`
4. `Category`

The order matters when importing a plain CSV without headers; for our import-ready file the `#columns` header spells out the order as well.

<figure style="text-align: center;">
  <img src="/assets/img/blog/anki-quantum-chinese/fields.png"
       alt="Anki Fields dialog for chinese_format listing Hanzi, Pinyin, English, and Category."
       style="width: 75%; max-width: 560px;">
  <figcaption style="font-size: 0.9em;">
    Fig. 3. The four fields of the <code>chinese_format</code> note type.
  </figcaption>
</figure>

## 6. Configure the card template

Close the Fields dialog and click **Cards**. Anki opens the Card Types editor for `chinese_format`. Keep a single card type, `Card 1: Hanzi → Pinyin+English+Category`.

Set the **Front Template** to:

{% raw %}
```text
{{Hanzi}}
```
{% endraw %}

Set the **Back Template** to:

{% raw %}
```text
{{FrontSide}}

<hr id=answer>

{{Pinyin}}
<br>
{{English}}
<br>
{{Category}}
```
{% endraw %}

A few details about the template:

{% raw %}
- `{{FrontSide}}` repeats the question (the Hanzi) at the top of the back side, so the card stays readable when you flip it.
- `<hr id=answer>` is Anki's standard divider between the repeated question and the answer.
- Field names are case-sensitive: `{{Pinyin}}` works, `{{pinyin}}` does not.
- `<br>` puts Pinyin, English, and Category on separate lines.
{% endraw %}

Click **Save** and close the dialogs; Anki saves the template when you switch tabs. If the Chinese characters look small in the preview, the **Styling** tab is the place to set a CJK font such as `Noto Sans CJK SC` and a larger `.card` font size.

<figure style="text-align: center;">
  <img src="/assets/img/blog/anki-quantum-chinese/card-template.png"
       alt="Anki Card Types dialog showing the chinese_format back template with FrontSide, Pinyin, English, and Category fields."
       style="width: 100%; max-width: 760px;">
  <figcaption style="font-size: 0.9em;">
    Fig. 4. The back template and its preview for <code>chinese_format</code>.
  </figcaption>
</figure>

## 7. Import the CSV

The [Anki-ready CSV]({% link assets/csv/quantum_chinese_anki.csv %}) starts with Anki file headers (supported in Anki 2.1.54 and newer):

```csv
#separator:Comma
#html:false
#notetype:chinese_format
#deck:quantum_chinese
#columns:Hanzi,Pinyin,English,Category
约瑟夫森结,yuēsèfūsēn jié,Josephson junction,Hardware
传输子,chuánshūzǐ,Transmon,Hardware
...
```

In Anki, choose **File → Import** (or click **Import File** on the main window) and select `quantum_chinese_anki.csv`.

Those `#` lines tell Anki the separator, that the fields are plain text rather than HTML, the note type, the target deck, and the column names. Check that the import dialog shows:

- **Note type:** `chinese_format`
- **Deck:** `quantum_chinese`
- **Field separator:** Comma
- **Field mapping:** column 1 → `Hanzi`, column 2 → `Pinyin`, column 3 → `English`, column 4 → `Category`

If the note type or deck do not exist, Anki leaves them unset and you can select them manually in the dialog. Do not map columns to anything else: only these four fields belong on the card.

Anki uses the **first field** to detect duplicates, so `Hanzi` is the identity of each note. Keep the Hanzi values unique. With the default duplicate handling, importing an updated file updates existing notes instead of creating duplicate cards, which makes it easy to fix a pinyin typo or add a new word later. When the import finishes, Anki reports the number of notes added or updated.

## 8. Review and maintain

Studying is the easy part now: open the `quantum_chinese` deck and grade each card **Again**, **Hard**, **Good**, or **Easy**. Anki schedules the next review accordingly, and the counts in Fig. 1 show what is waiting each day.

To grow the deck, add rows to `quantum_chinese.csv` in a spreadsheet (save as UTF-8 CSV), regenerate the four-column Anki-ready copy with the `#` headers, and import it again; existing Hanzi entries are updated in place. Export the deck as an `.apkg` file now and then as a backup, and use AnkiWeb sync if you want to review on a phone.

## References

- [Anki downloads](https://apps.ankiweb.net/)
- [Anki manual — Importing text files](https://docs.ankiweb.net/importing/text-files.html)
