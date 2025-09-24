# AI Assistant Setup Instructions

The AI Assistant feature requires a Google Gemini API key to function properly. Follow these steps to set it up:

## Step 1: Get Your Gemini API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated API key

## Step 2: Configure the API Key

1. Create a file named `.env.local` in the root directory of your project
2. Add the following content to the file:

```
GEMINI_API_KEY=your_actual_api_key_here
```

Replace `your_actual_api_key_here` with the API key you copied from Google AI Studio.

## Step 3: Restart the Development Server

After adding the API key:

1. Stop the development server (Ctrl+C)
2. Run `npm run dev` again

## Step 4: Test the AI Assistant

1. Log in to the application
2. Navigate to the AI Assistant section
3. Try asking a question to verify it's working

## Troubleshooting

### Error: "AI assistant is not configured"
- Make sure you've created the `.env.local` file
- Verify the API key is correct and doesn't have extra spaces
- Restart the development server after adding the API key

### Error: "API key invalid" or "Authentication failed"
- Check that your API key is valid and active
- Ensure you haven't exceeded your API quota
- Verify the API key format is correct

## Security Notes

- Never commit your `.env.local` file to version control
- Keep your API key secure and don't share it publicly
- The `.env.local` file is already included in `.gitignore`

## API Usage

The AI Assistant uses Google's Gemini API for:
- Answering academic questions
- Providing career guidance
- Analyzing student performance data (for teachers)
- Supporting both English and Punjabi languages

Make sure you understand Google's API usage policies and pricing before using the service.
