<div align="center">
  <img src="banner.png" alt="Chatbot with RAG Banner" width="100%" />

  # 🤖 Build Your Own Smart AI Chatbot

  *A completely beginner-friendly guide to building an AI assistant that can read your documents!*
</div>

---

## 🌟 What is this project?
Have you ever wanted to build your own ChatGPT? What if your ChatGPT could also read your personal PDF documents and answer questions based on them? 

That is exactly what this project does! We split the project into **3 easy-to-understand phases** so anyone can learn how it works.

1. **Phase 1: The Chat Window** — We build the website interface where you type and see messages.
2. **Phase 2: Connecting an AI Brain** — We plug our text interface into a super-smart AI model. 
3. **Phase 3: Giving the AI a Document** — We let the AI read a PDF file to answer questions accurately!

---

<div align="center">
  <img src="setup.png" alt="Setup Guide Illustration" width="80%" />
</div>

## 🚀 Absolute Beginner's Setup Guide
Follow these steps exactly. You don't need any coding experience to get this running on your computer!

### Step 1: Install Python 🐍
Python is the language that makes this magic happen. 
* **If you are on Windows or Mac:** Go to [python.org/downloads](https://www.python.org/downloads/) and download the latest version. **Crucial:** On Windows, when the installer pops up, firmly **CHECK the box that says "Add Python.exe to PATH"** before hitting Install.
* **If you are on Linux:** Open your terminal and type `sudo apt install python3 python3-pip`.

### Step 2: Install "Pipenv" 📦
"Pipenv" is a virtual bubble. We use it to install our project's tools without messing up the rest of your computer.
Open your Computer's Terminal (or Command Prompt) and type this, then hit Enter:
```bash
pip install pipenv
```

### Step 3: Download the Project & Enter the Bubble 🫧
1. Open your terminal and go to the folder where you saved this project.
2. Tell Pipenv to install all the tools we need automatically:
   ```bash
   pipenv install
   ```
3. Now, "activate" and enter your new virtual bubble:
   ```bash
   pipenv shell
   ```

### Step 4: Get Your Free AI Key 🔑
We need a key to talk to the AI brain (Groq). 
1. Go to [console.groq.com](https://console.groq.com/) and create a free account.
2. Click "API Keys" on the left and create a new one. Copy the text.
3. Paste that key into your terminal so your project can use it. 

**If you use Windows:**
```cmd
set GROQ_API_KEY="paste_your_key_here"
```
**If you use Mac or Linux:**
```bash
export GROQ_API_KEY="paste_your_key_here"
```

---

## 🛠️ How does the code work? (A Simple English Breakdown)

For those curious, here is exactly how the 3 Python files work behind the scenes, line-by-line!

### 🟢 Phase 1: Drawing the Website (`phase_1.py`)
This file is only interested in making the website look nice and act like a messenger app.

```python
import streamlit as st
st.title('Ask Chatbot!')
```
* **What it means:** "Streamlit" is a magic tool that turns Python text into a lively website. `st.title` just writes "Ask Chatbot!" at the top of the webpage!

```python
if 'messages' not in st.session_state:
    st.session_state.messages = []
```
* **What it means:** Unlike a normal app, web pages have no memory; they forget everything when you click a button! This piece of code creates a "memory box" (`session_state`) to save your chat messages.

```python
prompt = st.chat_input('Pass your prompt here')
```
* **What it means:** This single line creates the fancy text box at the bottom of the screen where you type your questions.

### 🟡 Phase 2: Adding the AI (`phase_2.py`)
Now we introduce the smart part. We take what you typed and send it to the AI!

```python
from langchain_groq import ChatGroq
```
* **What it means:** We bring in a helper library called LangChain. It acts as the bridge translating our code to the Groq AI service.

```python
groq_chat = ChatGroq(
        groq_api_key=os.environ.get("GROQ_API_KEY"), 
        model_name="llama3-8b-8192"
)
```
* **What it means:** We establish a connection to the Groq AI using the secret key you generated in Step 4. We specifically select the "llama3" brain to answer us!

```python
response = chain.invoke({"user_prompt": prompt})
st.chat_message('assistant').markdown(response)
```
* **What it means:** We send your question to the AI, wait a second for it to think, and then display its thought (`response`) on the screen as the "assistant".

### 🔴 Phase 3: Reading a PDF (`phase_3.py`)
Instead of just relying on whatever the AI learned on the internet, we give it a PDF file to read right now.

```python
from langchain.document_loaders import PyPDFLoader
```
* **What it means:** We import a special tool designed specifically to open and read PDF files.

```python
pdf_name = "./reflexion.pdf"
loaders = [PyPDFLoader(pdf_name)]
```
* **What it means:** We point our system to a file named `reflexion.pdf` resting in our folder, and we load it into memory.

```python
index = VectorstoreIndexCreator(
    embedding=HuggingFaceEmbeddings(model_name='all-MiniLM-L12-v2'),
    text_splitter=RecursiveCharacterTextSplitter(...)
).from_loaders(loaders)
```
* **What it means:** A computer doesn't read the way humans do. This code takes the PDF, rips it into tiny sentence fragments, translates those fragments into numbers (Vector Embeddings), and stores them in a highly organized "Vector Database".

```python
chain = RetrievalQA.from_chain_type(...)
result = chain({"query": prompt})
```
* **What it means:** When you type a question, the program rapidly searches the Vector Database for the 3 sentences in the PDF that best match your question. It grabs those sentences, hands them to the AI, and says, *"Answer the user's question, but use ONLY these 3 sentences from the PDF as your source!"*

---

## ▶️ Time to Play! RUN YOUR APP!
Once your setup is done, you just need to tell your computer to run the file. Inside your terminal (while inside your pipenv bubble), type:

```bash
# To launch Phase 1 (Just the UI)
streamlit run phase_1.py

# To launch Phase 2 (UI + AI Brain)
streamlit run phase_2.py

# To launch Phase 3 (UI + AI + PDF Reader)
streamlit run phase_3.py
```

A webpage will pop open on your screen instantly. **Congratulations, you just built an AI! 🎉**
