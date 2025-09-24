<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1jMdp5-jyIqZ0mh3Oof5sn9BCC5Om7Vb0

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set up the AI Assistant (optional but recommended):
   - Get your Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a `.env.local` file in the root directory
   - Add: `GEMINI_API_KEY=your_actual_api_key_here`
   - See [AI_ASSISTANT_SETUP.md](AI_ASSISTANT_SETUP.md) for detailed instructions
3. Run the app:
   `npm run dev`
