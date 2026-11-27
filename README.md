(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& e:\Documents\Learnings\LangChain\venv\Scripts\Activate.ps1)

py install 3.12   
cd e:\Documents\Learnings\LangChain
py -3.12 -m venv venv    

 e:\Documents\Learnings\LangChain>  .\venv\Scripts\Activate.ps1 

pip install -r requirements.txt
python -m pip install langchain-groq   
python -m pip install python-dotenv     

Sample .env

HF_TOKEN = "hf_"
LANGCHAIN_API_KEY = "lsv2_pt_"
LANGCHAIN_PROJECT="Workspace 1"
GROQ_API_KEY="gsk_"
PINECONE_API_KEY="pcsk_"
WEAVIATE_API_KEY="b2V"
TAVILY_API_KEY="tvly-"
PINECONE_ENV = "https://ragi-.pinecone.io"