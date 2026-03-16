
# Detector de Fake News com Inteligência Artificial

Projeto de **Machine Learning e NLP** que classifica notícias como verdadeiras ou falsas.

Este projeto demonstra:

- processamento de texto
- machine learning
- criação de API
- testes automatizados

---

# Estrutura do Projeto

fake-news-detector

data/
carregamento de dataset

preprocessing/
limpeza de texto

models/
modelo de machine learning

api/
API para previsões

tests/
testes automatizados

---

# Tecnologias

- Python
- Scikit‑learn
- FastAPI
- Pytest

---

# Instalação

Instale as dependências:

pip install -r requirements.txt

---

# Rodar API

uvicorn api.app:app --reload

A API ficará disponível em:

http://127.0.0.1:8000

---

# Fazer previsão

Exemplo:

http://127.0.0.1:8000/predict?text=aliens%20landed%20yesterday

---

# Rodar testes

pytest

---

# Possíveis melhorias

- usar dataset real de fake news
- adicionar modelo BERT
- adicionar interface web
- treinar com milhões de notícias

---

# Aviso

Projeto para **estudo e demonstração de IA**.
