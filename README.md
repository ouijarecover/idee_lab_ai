# Idee Lab AI — User Guide

Version 1.0 · ouijarecover & pcrecover

This guide covers Windows and Android. Dutch names in bold match the controls in the app.

**Choose your language on Windows or Android.** In the Dutch interface, open **Onderdelen → App → Instellingen**. Under **Interface language / Interfacetaal**, select **English**. The app remembers your choice, and Help uses the same language. In English, open **Sections → App → Settings** to switch back to Dutch.

## Getting started

### Windows

1. Open **Onderdelen → AI en training → Modellen**, select a GGUF language model, and click **Laden** (Load).
2. Open **Chat** and type a question, such as “Explain how a bicycle brake works in three sentences.”
3. Press **Ctrl+Enter** to send. The app shows progress while it loads the model and writes the answer.

Chat runs the selected language model on your PC. Photos, videos, music, and speech use tools of their own. Open **Modellen** to see which text, image, and video models are available. Downloading models requires an internet connection.

Open **Mijn bestanden** (My files) to find media you created and text you saved. To search earlier conversations as well, click **Zoeken** or press **Ctrl+K**. Select a result and press **Enter** to open it.

### Android

Open **Modellen**, select a GGUF language model, and tap **Laden**. In **Chat**, type your question and tap **Verzenden** (Send). To create a photo, open **Foto maken** and describe the image you want.

## Chat and conversations

### Windows

**Start a request.** Under **Wat wil je doen?** (What would you like to do?), choose text, a photo, music, or video, or let the app choose. Describe the result you want. For music, for example, mention the instruments, mood, and tempo.

**Revise an answer.** Tell the app what to change in the same conversation. Under a text response, choose **Maak korter** to shorten it or **Leg eenvoudiger uit** for a simpler explanation. Use **Gebruik in…** to send the answer to the speech tool. Under **Berichtopties**, you can copy the answer or save it as TXT or PDF.

**Stop or resume.** Click **Stoppen** to interrupt a request. If **Opnieuw proberen** (Retry) appears, it reuses your original question and attachments. Choose **Eerder gesprek openen** to resume a saved conversation. In compact view, **Meer opties** reveals additional chat controls.

### Android

Choose the type of task and describe the result. Tap **Eerder gesprek openen** to continue a saved conversation.

## Attachments and PDF sources

### Windows

**Attach a file.** In Chat, click **Bestand bijvoegen…** and select a file. Wait for the reading status to appear. Choose **Bekijk inhoud** to see what the AI can use. Then ask a question such as “Summarize this document” or “Create an illustration for this story.”

| File type | What the app reads |
|---|---|
| TXT or Markdown | The text of the file |
| PDF | Text from each page |
| Photo | A description from the local image model |
| Video | The first frame |
| WAV audio | File details, including duration and channel count |

**Check a quotation.** Click **Bekijk bron** beside a linked passage. **Open pagina** opens the corresponding page of the original PDF. **Zoek in PDF** finds a page containing your search term. Use **Vorige pagina** or **Volgende pagina** to move between pages.

**If an attachment fails to load**, make sure the file or image model is available, then click **Opnieuw lezen** (Read again). A scanned PDF with no readable text needs optical character recognition (OCR) first. The portable and installed Windows editions start the bundled image reader automatically. Older installations require the local image model to be available in Ollama.

### Android

In Chat, tap **Bestand bijvoegen** and select a document on your device. Once the app finishes reading it, ask a question about its contents.

## My files and photos

### Windows

Open **Mijn bestanden** and choose **Foto’s** (Photos), **Video’s** (Videos), **Muziek** (Music), or **Documenten** (Documents). The number on each folder shows how many files it contains. Choose **Alle bestanden doorzoeken…** to search across all four folders. Click **‹ Alle mappen** to return to the folder list.

| To do this | Select a file, then… |
|---|---|
| Open or play it | Click the blue action button. |
| Manage or reuse it | Open **Bestandsacties** and choose **Map openen** (Open folder), **Hernoemen** (Rename), **Opslaan als** (Save as), or **Gebruik in nieuwe opdracht** (Use in a new request). |
| Remove an object from a photo | Choose **Bestandsacties → Foto bewerken → AI-gum**. Set the brush size and paint over the object. Use **Ongedaan maken** to undo a stroke or edit. Compare the result with the slider and save a new version. |
| Loop part of a song or video | Choose **Bestandsacties → Fragment herhalen**, enter the start and end times in seconds, then click **Herhaal fragment**. Click **Stop** to end playback. For music generated in Chat, you can also adjust the tempo there. |
| Delete it permanently | Choose **Bestandsacties → Bestand verwijderen…**. Check the filename and confirm with **Verwijderen**. |

### Android

Open **Mijn bestanden**, choose a folder, and tap a file to open, rename, or save it. To delete it permanently, choose **Bestand verwijderen…** and confirm with **Verwijderen**.

To edit a photo, tap **Foto bewerken**, choose **AI-gum**, and paint over the object. Tap **Vergelijk met origineel** to compare the edit with the original. Choose **Bewaar als nieuwe versie** to keep both versions.

## Speech, translation, and proofreading

### Windows

**Read text aloud.** Open **Spraak en zang**, type or paste text, and choose the language and speaking speed. Click **Test stem** to hear a sample. Click **Lees tekst voor** to read the text aloud, or select a sentence to hear just that part. Use **Pauze**, **Hervatten**, or **Stop voorlezen** to pause, resume, or stop playback.

**Set a pronunciation.** Open **Uitspraak van namen en afkortingen**, enter the written name or abbreviation and how it should sound, then click **Test uitspraak**. Click **Opslaan** to use that pronunciation for the selected language. The displayed spelling stays the same.

**Translate or proofread.** Choose the source language under **Vertaal van** and the target language under **Vertaal naar**. Select a tone and click **Vertalen**. To proofread Dutch, choose **Nederlands** in both fields and click **Tekst verbeteren**. Review the result, then copy it with **Kopieer vertaling**, listen to it, or send it to another tool with **Gebruik in…**.

**Use writing tips and files.** Available suggestions appear below your text as you type. Click **Toepassen** to apply a suggestion or **Volgende** to see another. Under **Bestand** you can open, save, or save as. Under **Bewerken** you can copy, paste, or undo.

### Android

Open **Spraak en zang** to type, dictate, or listen to text. Choose the language and speaking speed. Under **Vertaler**, choose the source and target languages. Use **Bestand** to open or save text.

## Models, applications, and training

### Windows

**Load a model.** Open **Modellen**. Under **Op dit toestel** (On this device), select an installed model and click **Laden**. You can also import a GGUF file or download a model. Smaller models generally use less memory. Check **Modelupdates** for available updates.

**Compare models.** Choose **Vergelijk AI-modellen** to compare answers to the same test question side by side. In Chat, you can save a question for testing under **Berichtopties**.

**Work with examples.** Open **Onderdelen → AI en training → Toepassingen** for tasks such as language practice or programming. Under **Onderdelen → AI en training → Training**, save a question together with an example of the answer you want. The app uses relevant examples when answering new questions in that application.

### Android

Select a language model under **Modellen** and tap **Laden**. Under **Klaar voor gebruik**, you can see which image and video models are available. Open **Onderdelen → AI en training** to find **Toepassingen** and **Training**.

## Settings, storage, and keyboard shortcuts

### Windows

**Appearance and responses.** Open **Onderdelen → App → Instellingen** to change the theme, colors, text size, or response style. Under **Geavanceerd**, you can set the maximum answer length. Your question, attachments, conversation history, and answer all share the model’s available context space.

**Compact view.** Choose **Weergave → Compact** to show fewer controls. On screens with additional controls, click **Meer opties** to reveal them.

**Storage.** The app stores models and working data in the `ai-models` folder next to `Idee_lab_ai.exe`. New Windows installations place the `Foto`, `Video`, and `Muziek` folders next to the app. Older installations use `ai-models/Media`. Conversations are stored in `Gesprekken`. Choose **Opslaan als** to save a copy to a location of your choice.

**Drafts and shortcuts.** Chat and Speech save changes to drafts about every two seconds.

| Shortcut | Action |
|---|---|
| Ctrl+K | Search the app |
| Ctrl+Enter | Send a chat question |
| Ctrl+O | Open a file while editing speech text |
| Ctrl+S | Save the current speech text |
| Ctrl+Shift+S | Save the speech text under a new name or location |

### Android

Open **Instellingen** to adjust text size and response settings. Find generated media under **Mijn bestanden**. Choose **Opslaan als** to select a save location on your device.

