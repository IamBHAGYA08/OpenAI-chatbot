

# 🚀 **Enhanced Q&A Chatbot with OpenAI + LangChain + Streamlit**

A simple yet powerful **AI chatbot** built using:

* **Streamlit** (UI)
* **LangChain** (prompt + chain)
* **OpenAI GPT Models** (LLM)
* **LangSmith** (optional LLMOps tracing & monitoring)

This chatbot allows users to ask questions, choose OpenAI models, adjust parameters, and get intelligent responses — all in a clean Streamlit interface.

---

## 🌟 **Features**

✅ Simple and beautiful **Streamlit interface**
✅ Supports **GPT-4o, GPT-4-Turbo, GPT-4**
✅ Adjustable **temperature** and **max tokens**
✅ User-provided or `.env`-based API key
✅ Integrated **LangChain prompt templates**
✅ Optional **LangSmith tracing** for LLMOps
✅ Clean and modular code design

---

## 📁 **Project Structure**

```
universal-ai-assistant/
│── app.py
│── .env
│── requirements.txt
│── README.md
```

---

## 🛠️ **Installation & Setup**

### 🔹 1. Clone the project (or download ZIP)

```bash
git clone https://github.com/your-username/universal-ai-assistant
cd universal-ai-assistant
```

### 🔹 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 🔹 3. Create `.env` file

```
OPENAI_API_KEY=sk-your-openai-key
LANGCHAIN_API_KEY=ls-your-langsmith-key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=Simple Q&A Chatbot With OPENAI
```

> **Note:**
> LangSmith API key is optional.
> You can remove it if you don’t want model tracing.

---

## ▶️ **How to Run**

Run the Streamlit app:

```bash
streamlit run app.py
```

Then open the URL shown in the terminal (usually: [http://localhost:8501](http://localhost:8501))

---

## 💬 **How to Use the Chatbot**

1. Enter your **OpenAI API key** in the sidebar
2. Select the model (GPT-4o, GPT-4-Turbo, or GPT-4)
3. Adjust **Temperature** and **Max Tokens**
4. Ask your question
5. The model will respond instantly

---

## 🧠 **How It Works**

The chatbot follows this flow:

```
User Input → LangChain Prompt → OpenAI GPT Model → Response → Streamlit UI
```

Your code uses:

* **ChatPromptTemplate** → creates the system + user prompt
* **ChatOpenAI** → connects to OpenAI model
* **StrOutputParser** → extracts clean text
* **Chain.invoke()** → executes the LLM chain

Optional:
LangSmith captures tracing, errors, latency & model performance.

---

## 📌 **Requirements**

```
streamlit
openai
langchain
langchain-openai
langchain-core
python-dotenv
```


---

## 🛡️ **Security Notes**

* Do **NOT** hardcode API keys in your code.
* Keep `.env` file private.
* Never share your `sk-` or `ls-` keys publicly.

---

## 🤝 Contributing

Pull requests are welcome.
For major changes, please open an issue first to discuss.


---

## 📩 Contact

For questions or improvements:
**Bhagya Lakshmi A**

---


