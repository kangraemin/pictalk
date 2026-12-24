# Pictalk

An Android prototype that turns a photo into tappable picture cards, so a child who finds speaking hard can build a sentence and have the phone say it in Korean.

> **한국어 요약**
> 말로 표현하기 어려운 아이가 사진 한 장으로 그림카드를 만들고, 카드를 눌러 문장을 만들어 소리로 들려주는 안드로이드 시제품이에요.
> 사진 분석과 문장 다듬기는 휴대폰 안에서 도는 Gemma 4 모델이 맡도록 만들었어요.
> 아직 출시한 앱이 아니고, 아래 "Known gaps"에 적은 미완성 부분이 있어요.

AAC (augmentative and alternative communication) means communicating with pictures, symbols or devices instead of, or alongside, speech. Most AAC boards make you search for the right card. Pictalk tries to start from the situation the child is in.

## What it does

```text
photo of a hospital waiting room
   → 4 to 6 cards such as  아파요 · 기다려요 · 물 주세요 · 화장실
   → child taps 물 주세요 + 아파요
   → the model joins them into one natural sentence
   → Korean text-to-speech reads it aloud
```

The card words above are the example given to the model in its prompt, not a recorded result.

- **Cards from a photo.** Pick a picture; the model suggests things to say, and each one is matched to a pictogram.
- **Ready-made boards.** Five categories (feelings, food, actions, places, body and health) with up to 20 cards each. One tap speaks the card.
- **Sentence bar.** Tap several cards, press 읽기 (read), and hear the whole sentence.

## Interesting parts

**The prompt asks what the child wants to say, not what is in the picture.**
An image model naturally lists objects: "chair, nurse, clock". That is little use to someone who needs the toilet. The prompt tells the model not to list what it sees and to suggest words needed to communicate in that situation, with a hospital and a restaurant as examples. See [`GemmaRepositoryImpl.kt`](data/src/main/java/com/kangraemin/pictalk/data/repository/GemmaRepositoryImpl.kt).

**The photo has no upload path.**
Photos of children should not need a server. The app runs Gemma 4 E4B on the phone through MediaPipe LLM Inference. The only network requests in the code are two downloads: the pictograms and the model file.

**Free-form model output becomes a fixed set of cards.**
The reply is split on commas and trimmed. Anything longer than ten characters is dropped, and at most six items are kept. Each remaining word is matched to an [ARASAAC](https://arasaac.org) pictogram by keyword. If no pictogram matches, the card still appears with text only.

**A failed rewrite does not leave the child silent.**
If the model cannot rewrite the tapped cards into a sentence, the app joins the words as they are and reads those. See [`AiPresenter.kt`](feature/main/src/main/java/com/kangraemin/pictalk/feature/main/AiPresenter.kt).

**Downloads can be interrupted.**
Pictograms are fetched 20 at a time and files already on the phone are skipped on the next run. The model is written to a temporary file and renamed only when complete, so a half-downloaded model is never loaded. An interrupted model download starts again from the beginning.

## How it fits together

```mermaid
flowchart LR
  A[Photo] --> B[Resize to 512 px]
  B --> C[Gemma 4 on the phone]
  C --> D[Words]
  D --> E[Match to ARASAAC pictograms]
  E --> F[Child taps cards]
  F --> G[Gemma joins them into a sentence]
  G --> H[Korean text-to-speech]
```

| Module | Role |
|---|---|
| `:app` | Entry point, theme, dependency wiring |
| `:feature:main` | Screens and presenters (Jetpack Compose, Slack Circuit) |
| `:domain` | Models and repository interfaces, plain Kotlin with no Android dependency |
| `:data` | Pictogram download, model download, Gemma inference |

`:feature:main` depends on `:domain` only, so the screens never touch MediaPipe or the network code directly.

## Build it

You need JDK 17, the Android SDK (API 35), and a device on Android 8.0 (API 26) or later. No API key is needed.

```bash
./gradlew assembleDebug
./gradlew installDebug   # with a device connected
```

Plan for a heavy first launch. The app downloads about 10,000 pictograms before the home screen opens, then fetches the model file, which is about 3.5 GB. Use Wi-Fi.

## Tests

The `:data` module has 11 unit test cases covering card parsing, prompts and model file handling:

```bash
./gradlew :data:testDebugUnitTest
```

The test file in `:feature:main` still refers to an older version of the screen state and will not compile until it is updated.

## Known gaps

This is a proof of concept, not a released app.

- **The camera button does not work yet.** The file provider name in `Ai.kt` differs from the one in the manifest. Use the gallery button.
- **Feelings and places boards come up empty.** The code filters on category names that ARASAAC's current data does not use. Food, actions and body do match.
- **Retry after a failed model download does nothing** until the app is restarted.
- **If the model fails on a photo, no message is shown.** The card area just stays empty.
- **A broken pictogram stays broken.** Pictograms are written straight to their final file, so one cut off mid-download is skipped as already present on the next run.
- **Pressing 읽기 again on an unchanged sentence stays silent.** Speech starts only when the sentence text changes.
- The image option for the model is not configured explicitly, and the repository holds no recorded result of a photo run on a device.
- The interface is Korean only.
