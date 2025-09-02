# Text Summarization API

This is a simple Node.js (Express) API that summarizes text using the OpenAI API.

## Setup

1.  **Install dependencies:**
    ```bash
    npm install
    ```

2.  **Create a `.env` file:**
    Create a `.env` file in the root of the project and add your OpenAI API key:
    ```
    OPENAI_API_KEY=your_key_here
    ```

3.  **Start the server:**
    ```bash
    npm start
    ```
    The server will run on port 3000.

## API Endpoint

### POST /summarize

Summarizes the text provided in the request body.

**Request Body:**
```json
{
  "text": "Your text to summarize here..."
}
```

**Example cURL Request:**
```bash
curl -X POST http://localhost:3000/summarize \
-H "Content-Type: application/json" \
-d '{
  "text": "Jupiter is the fifth planet from the Sun and the largest in the Solar System. It is a gas giant with a mass one-thousandth that of the Sun, but two-and-a-half times that of all the other planets in the Solar System combined. Jupiter is one of the brightest objects visible to the naked eye in the night sky, and has been known to ancient civilizations since before recorded history."
}'
```

**Success Response:**
```json
{
  "summary": "Jupiter, the largest planet in our solar system and the fifth from the Sun, is a gas giant with a mass greater than all other planets combined. It is a bright object in the night sky, known since ancient times."
}
```
