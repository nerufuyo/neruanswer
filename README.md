<img src=".github/banner.jpg" alt="NeruAnswer: a page of question words with one question highlighted and the answer in the margin" width="100%">

# NeruAnswer

**So, tell me about yourself.**
I'm a Chrome extension for interview practice. I look for an interview question on the page you have open, send it to OpenAI or Gemini with your own key, and show the answer in a floating box.

**Can you keep a secret?**
Your key stays in this browser, in `chrome.storage.local`, but it is not encrypted. The question text goes to OpenAI or Google, whichever you pick.

**How do you recognise a question?**
By common page selectors, and by words like "tell me", "walk me through", "jelaskan" and "ceritakan". I read English and Indonesian, and answer in either.

**What are your strengths?**
You can drag, minimize, lock and close the box, copy the answer or ask for another one. I keep the last 50 answers, and reuse one if the same question comes back within 24 hours.

**When can you start?**
After two small fixes, since I don't load as committed:
1. Add `icon16.png`, `icon48.png` and `icon128.png` to `icons/` (sizes are in `icons/README.md`), and take `process` out of `utils/config.js`, because it does not exist in a browser.
2. Open `chrome://extensions`, turn on Developer mode, click "Load unpacked" and pick this folder. There is no build step.
3. Open the popup, choose a provider and paste a key from [OpenAI](https://platform.openai.com/api-keys) or [Google](https://makersuite.google.com/app/apikey). The popup has a button to test it, and the language and auto-detect settings. No `.env` file is read.

**Disclaimer**: This extension is created for learning purposes and interview practice. Please ensure usage complies with the policies of the interview platform being used. The developer is not responsible for misuse of this extension.

Plain JavaScript, Manifest V3, asking `gpt-3.5-turbo` or `gemini-pro`. MIT License.
