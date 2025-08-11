# 🎥✨ YouTube Summarizer — *Your Time-Saving Superpower*  

> ⏳ **Stop watching for hours — start learning in minutes.**  
Paste a YouTube link, hit Summarize, and let AI give you the *gold nuggets* of knowledge.  

🌍 **Live App:** [🚀 Click here to try now!](https://yt-summ-145372985046.us-central1.run.app/)  

---

## 🌟 Why You'll Love It  

- 🕒 **Save Time** — 1-hour video ➡ 1-minute summary  
- 🧠 **Learn Smarter** — Skip the fluff, keep the essence  
- 🎯 **Stay Focused** — Perfect for students, professionals, researchers  
- 🤖 **Powered by AI** — Summaries that *actually make sense*  

---

## 🖼 Preview *(Concept)*  

**Step 1:** Paste your YouTube link  
**Step 2:** Click Summarize  
**Step 3:** Read & relax 😎  

![Preview GIF](demo.gif)  
*(Add your actual app screenshot or GIF here)*  

---

## 🛠 Built With  

| Layer        | Tech Used |
|--------------|-----------|
| **Backend**  | Flask / FastAPI (Python) |
| **AI Engine**| OpenAI GPT Model |
| **Transcript**| `youtube-transcript-api` |
| **Hosting**  | Google Cloud Run (serverless) |

---

## ⚡ How It Works *(Under the Hood)*  

```mermaid
flowchart TD
    A[User] --> B[Paste YouTube Link]
    B --> C[Transcript Extraction via youtube-transcript-api]
    C --> D[Send Transcript to OpenAI API]
    D --> E[Get Short & Crisp Summary]
    E --> F[Display on Web Interface]
