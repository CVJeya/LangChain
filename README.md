(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& e:\Documents\Learnings\LangChain\venv\Scripts\Activate.ps1)

py install 3.12   
cd e:\Documents\Learnings\LangChain
py -3.12 -m venv venv    

 e:\Documents\Learnings\LangChain>  .\venv\Scripts\Activate.ps1 

pip install -r requirements.txt
python -m pip install langchain-groq   
python -m pip install python-dotenv     

