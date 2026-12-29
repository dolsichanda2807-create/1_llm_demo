# 1_llm_demo
Learning llm 1st program 
from langchain_groq import ChatGroq

llm_balan = ChatGroq(groq_api_key="API_KEY",
                     model="openai/gpt-oss-20b")

question = input("What's your question? ")
if question:
    response = llm_balan.invoke(question)
    print(response.content)
