# Book Summary & Flashcard Generator

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Runs on](https://img.shields.io/badge/runs%20on-Google%20Colab-yellow)
![Powered by](https://img.shields.io/badge/powered%20by-Gemini%20Flash-8E75B2)

Turn any PDF book into AI-generated **chapter summaries, key insights, and flashcards**, through an interactive Streamlit UI — all from a single Google Colab notebook.

## Features

- 📤 Upload one or more PDF books
- ✂️ Automatic chapter splitting
- 📝 Per-chapter summaries and key insights, powered by Gemini Flash
- 🧠 Auto-generated Q&A flashcards for each summarized chapter
- 💾 Download all generated notes as a single text file

## How It Works

This runs as a **Google Colab notebook**, not a standalone repo you clone and run locally. `BookSummary.ipynb`:

1. Installs its dependencies (`streamlit`, `pymupdf`, `google-genai`, `pyngrok`)
2. Asks for a Gemini API key and an ngrok authtoken (kept only in the Colab runtime's memory, never written to disk)
3. Writes out a small Streamlit app and launches it in the background
4. Tunnels it through ngrok so you get a public URL to open the app in your browser

## Getting Started

1. Open [`BookSummary.ipynb`](BookSummary.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Run the cells in order.
3. When prompted, enter:
   - Your **Gemini API key** ([Google AI Studio](https://aistudio.google.com/app/apikey))
   - Your **ngrok authtoken** ([ngrok.com](https://dashboard.ngrok.com/get-started/your-authtoken))
4. Click the public URL printed by ngrok to open the app.
5. Upload a PDF, pick which chapters to summarize, and click **Generate**.

## Sample Output

| Upload & chapter selection | Generated summary & insights |
| --- | --- |
| ![Upload screen](sample-1.png) | ![Chapter summary and key insights](sample-3.png) |

| Auto-generated flashcards |
| --- |
| ![Flashcards](sample-4.png) |

## Notes & Limitations

- Chapter splitting looks for "Chapter N" style headings; PDFs without them are treated as a single chapter.
- Scanned PDFs (pages saved as images, with no selectable text) cannot be read; the app says so instead of failing.
- Each Colab session (and its ngrok URL) is temporary — re-run the notebook to get a fresh link.
- The app calls `gemini-flash-latest`, Google's alias for its newest Flash model, so it keeps working when older
  model versions are retired. If that model is unavailable or overloaded it tries `gemini-3.8-flash`,
  `gemini-3.6-flash` and `gemini-3.5-flash-lite`, and if all are busy it waits and tries again before
  showing a short "try again in a minute" message.

## License

This project is licensed under the [MIT License](LICENSE).
