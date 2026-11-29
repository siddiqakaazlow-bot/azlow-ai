Here is the complete, production-ready Python code for your web app. You can copy and paste this directly into your **`app.py`** file:

```python
import os
import streamlit as st
from google import genai
from google.genai import types

# 1. Page Configuration
st.set_page_title("Azlowi AI Assistant")
st.title("⚡ Azlowi AI")
st.write("Your brilliant, fast, and reliable AI assistant.")

# 2. Securely Retrieve API Key from Streamlit Secrets or Environment Variables
api_key: str | None = os.environ.get("GEMINI_API_KEY")
if not api_key:
    try:
        api_key = st.secrets["GEMINI_API_KEY"]
    except Exception:
        api_key = None

if not api_key:
    st.error(
        "API Key not found! Please configure GEMINI_API_KEY in your Streamlit Cloud Secrets "
        "or set it as an environment variable."
    )
    st.stop()

# 3. Initialize the Google GenAI Client
client = genai.Client(api_key=api_key)

# 4. Initialize Chat Session with System Instructions
if "chat" not in st.session_state:
    system_prompt = (
        "You are a brilliant, helpful, fast, and reliable AI assistant named Azlowi. "
        "Provide direct, accurate, and articulate answers."
    )
    config = types.GenerateContentConfig(
        system_instruction=system_prompt,
        temperature=0.7,
    )
    # Using the fast and powerful Gemini model
    st.session_state.chat = client.chats.create(model="gemini-2.5-flash", config=config)

# 5. Initialize Conversation History State
if "messages" not in st.session_state:
    st.session_state.messages = []

# Display Past Messages in Chat UI
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# 6. Handle User Input & Generate Response
if user_input := st.chat_input("Ask Azlowi anything..."):
    # Append user message
    st.session_state.messages.append({"role": "user", "content": user_input})
    with st.chat_message("user"):
        st.markdown(user_input)

    # Generate assistant response
    with st.chat_message("assistant"):
        with st.spinner("Azlowi is thinking..."):
            try:
                response = st.session_state.chat.send_message(user_input)
                ai_response = response.text
                st.markdown(ai_response)
                
                # Append assistant response to history
                st.session_state.messages.append({"role": "assistant", "content": ai_response})
            except Exception as e:
                st.error(f"An error occurred: {e}")
```
