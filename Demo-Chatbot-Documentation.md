 # Overview
This project is an Study Podcast Assistant built with Streamlit, utilizing Llama 3 (8B-8192) through LangChain and the Groq API. The chatbot receives user input, processes it with an AI model, and generates a response.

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