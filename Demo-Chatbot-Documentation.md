 # Overview
   The **CSUSB Study Podcast Assistant** is an AI-driven chatbot that allows users to upload a podcast PDF and ask questions based on its content. It 
   uses **Streamlit** for the user interface and **LangChain** for document parsing and organizing the content for querying. The system leverages 
   **FAISS** for efficient document retrieval and **Llama 3** via the **Groq API** for generating accurate and contextually relevant responses. The 
   assistant enforces **rate-limiting** to ensure fair usage and **DoS protection** for system stability. Feedback from users helps improve the chatbot's 
   performance over time, ensuring continuous refinement and better user experience. 

# Installation

* ## Prerequisites
Ensure you have the following installed:

  * Python 3.8+
  * pip (Python package manager)
  * Virtual Environment (Optional but recommended
* ## Clone the Repository


``` bash
git clone https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1.wiki.git
cd csusb_spring2025_cse6550_team1 
```
 # Install Dependencies
```bash
pip install -r requirements.txt
```
# Set Up API Key

### Before running the application ,Set up your Groq API Key:

``` bash
export GROQ_API_KEY="your_api_key_here"  # Linux/Mac
set GROQ_API_KEY="your_api_key_here"  # Windows (cmd)
$env:GROQ_API_KEY="your_api_key_here"  # Windows (PowerShell)
```
# Running the Chatbot
### To launch the Streamlit app:
```bash
streamlit run app.py
```
 # Code Structure
## app.py
### 1. Imports:
```bash
import streamlit as st
import os
from langchain.chat_models import init_chat_model
from langchain.schema import SystemMessage, HumanMessage, AIMessage
```
* streamlit as st: This is used to create the interactive web application.
* os: This module is used to retrieve the GROQ_API_KEY environment variable for the Groq API connection.
* init_chat_model, SystemMessage, HumanMessage, AIMessage: These are part of LangChain, which is used to interact with the language model and manage message flows.

### 2. Retrieve the API Key:
```bash
apik = os.getenv("GROQ_API_KEY")
if not apik:
    st.error("Error: Please set your GROQ_API_Key variable.")
    st.stop()
```
* The os.getenv("GROQ_API_KEY") retrieves the Groq API key from the environment variables.
* If the API key is not set, the app shows an error message using st.error() and stops further execution with st.stop().

### 3. Initialize the Chat Model:
```bash
chat = init_chat_model("llama-3.1-8b-instant", model_provider="groq")
```
* init_chat_model initializes the chatbot model. It specifies the model to use ("llama-3.1-8b-instant") and sets the model provider to "groq", meaning the model will interact with Groq's API for inference.
### 4. Setting Up the Initial Messages:
```bash
messages = [SystemMessage(content="You are an AI assistant that will help.")]
```
* messages is initialized with a SystemMessage. This message acts as a system prompt to instruct the chatbot (Llama 3) on its role. It sets up the assistant's behavior as a helper.
### 5. Streamlit App Setup:
```bash
st.title(":blue[CSUSB] Chatbot Assistant")
st.header("Spring 2025 Team 1", divider="blue")
```
* st.title and st.header are used to display the title and a header for the Streamlit app.
* :blue[] syntax is used for applying color styling in Streamlit (blue here).
### 6. User Input:
```bash
user_input = st.text_input("Enter your Message:")
```

* st.text_input creates an input field where users can type their message to the chatbot.
### 7. Submit Button and Message Handling:
```bash
if st.button("Submit"):
    if user_input:
        messages.append(HumanMessage(content=user_input))
        response = chat.invoke(messages)
        ai_message = AIMessage(content=response.content)
        messages.append(ai_message)
        st.write(f"CSUSB Chatbot response: {response.content}")
    else:
        st.warning("Please enter a message before you submit.")
```
* The st.button("Submit") creates a submit button. When clicked, it checks if the user has entered a message.
* If a message is provided (if user_input:), it appends the user's message as a HumanMessage to the messages list.
* The chat.invoke(messages) sends the entire message history (including the system message and user's input) to the Groq model for processing.
* The model generates a response, which is then added as an AIMessage.
* The chatbot’s response (response.content) is displayed on the app using st.write().
* If the input field is empty and the user presses the button, a warning message is shown.

#  Running in Jupyter Notebook

To use this code in Jupyter Notebook, follow these steps:

  1.Install Jupyter (if not already installed)
```bash
pip install jupyter
```
2.Open Jupyter Notebook
```bash
jupyter notebook
```
3.Create a new Notebook and execute the following:
```bash
import os
from langchain.chat_models import init_chat_model
from langchain.schema import SystemMessage, HumanMessage, AIMessage
from IPython.display import display, HTML

# Fetch API key (from environment variable or manually)
apik = os.getenv("GROQ_API_KEY")
if not apik:
    raise ValueError("Error: Please set your GROQ_API_KEY environment variable.")

# Initialize the chat model with the provided API key
chat = init_chat_model("llama-3.1-8b-instant", model_provider="groq")

# Initialize conversation messages
messages = [SystemMessage(content="You are an AI assistant that will help.")]

# Function to display the chatbot UI in the notebook
def display_chatbot_ui():
    display(HTML('CSUSB Chatbot Assistant'))
    display(HTML('Spring 2025 Team 1'))
    
    user_input = input("Enter your Message: ")  # Get input from user

    if user_input:
        # Add user's input to the conversation
        messages.append(HumanMessage(content=user_input))
        
        # Get the response from the chatbot
        response = chat.invoke(messages)
        ai_message = AIMessage(content=response.content)
        
        # Add AI's response to the conversation
        messages.append(ai_message)
        
        # Display the response
        display(HTML(f'CSUSB Chatbot response: {response.content}'))
    else:
        display(HTML('Please enter a message before you submit.'))

# Display the UI and interact with the chatbot
display_chatbot_ui()
```
## Troubleshooting

* API Key Issue → Make sure the GROQ_API_KEY is set properly.
* ModuleNotFoundError → Execute pip install -r requirements.txt to install the necessary packages.
* Streamlit App Not Launching → Try restarting and run the app with streamlit run app.py.     