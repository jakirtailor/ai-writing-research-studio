AI Writing & Research Studio — Firebase AI Connected Starter

Included:
- Firebase Web App configuration for project: ai-writing-research-studio
- Firebase AI Logic Web SDK using Gemini Developer API backend
- Writing AI actions: proofreading, literary polishing, headings, child-friendly rewrite, Arabic tashkeel assistance
- AI connection test
- Seminar AI can analyze text manually pasted into the notes box

Important limitations:
- PDF/DOC/DOCX files are currently listed only; their contents are NOT parsed or uploaded.
- OCR, scanned PDF reading, reliable page-level citation verification, immutable cloud originals,
  authentication, cloud database, and cloud storage are NOT implemented yet.
- Seminar summary/coverage/reference actions only analyze text pasted into the notes box.
- App Check is not yet registered. Do not enable enforcement until the deployed website domain
  is registered and tested.
- Model availability and free-tier quotas can vary. The model selector allows choosing another
  model if the default is unavailable in your project.
- Review Google/Firebase data handling terms before sending confidential manuscripts.

How to test:
1. Serve this folder from a web server (for example GitHub Pages); do not rely on opening file:// directly.
2. Open AI Connection tab and press "AI connection test".
3. If the selected model is unavailable, choose another available model.
4. Test with a short non-confidential paragraph first.

Firebase SDK references:
https://firebase.google.com/docs/ai-logic/get-started?platform=web
