# Employee Attrition Prediction API 🚀

API de Machine Learning para prever a probabilidade de um funcionário deixar a empresa, utilizando XGBoost e servida via FastAPI em container Docker.

Pensada para times de RH / People Analytics e para quem quer estudar ML em produção (MLOps), com foco em subir rápido um modelo de attrition via HTTP.

## 🎯 Principais recursos

* Modelo XGBoost treinado no dataset público de attrition de funcionários.
* Servido via FastAPI com endpoints de health, informações do modelo e predição individual e em lote.
* Pronto para rodar com Docker Compose ou localmente.
* Scripts para treino do modelo, testes automatizados simples e cliente Python de exemplo.

## 📋 Pré-requisitos

* Python 3.9+
* Docker e Docker Compose
* Make (opcional, para facilitar comandos)

## 🧩 Ambiente virtual (recomendado)

Antes de instalar as dependências localmente, crie e ative um ambiente virtual Python:

```bash
# Criar ambiente virtual
python -m venv .venv

# Ativar no Linux/macOS
source .venv/bin/activate

# Ativar no Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Atualizar pip (opcional, mas recomendado)
pip install --upgrade pip
```

Depois disso, instale as dependências normalmente com:

```bash
pip install -r requirements.txt
```

## 🏗️ Estrutura do Projeto

```text
attrition-api/
├── app.py                  # API FastAPI
├── train_model.py          # Script de treinamento
├── test_api.py             # Script de testes de integração
├── client_example.py       # Cliente Python de exemplo para a API
├── requirements.txt        # Dependências Python
├── Dockerfile              # Configuração Docker
├── docker-compose.yml      # Orquestração Docker
├── Makefile                # Comandos automatizados
├── model/                  # Diretório dos modelos
│   ├── attrition_model.pkl
│   └── model_metadata.json
└── WA_Fn-UseC_-HR-Employee-Attrition.csv  # Dataset
```

## 🚀 Quick Start

> 🔎 Quer só testar rápido com Docker? Use a **Opção 1 (Make)**.
> Não tem `make` instalado? Use a **Opção 2 (Comandos Manuais)**.

### Opção 1: Usando Make

```bash
# 1. Treinar o modelo
make train

# 2. Construir a imagem Docker
make build

# 3. Iniciar a API
make run

# 4. Testar a API
make test

# 5. Ver logs
make logs

# 6. Parar a API
make stop
```

### Opção 2: Comandos Manuais (Docker/Docker Compose)

```bash
# 1. (Opcional) Criar e ativar ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\Activate.ps1  # Windows

# 2. Instalar dependências (se quiser rodar scripts locais)
pip install -r requirements.txt

# 3. Treinar o modelo
python train_model.py

# 4. Construir e executar com Docker Compose
docker-compose up --build -d

# 5. Testar a API
python test_api.py

# 6. Parar o container
docker-compose down
```

### Opção 3: Execução Local (sem Docker)

```bash
# 1. Criar e ativar ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\Activate.ps1  # Windows

# 2. Instalar dependências
pip install -r requirements.txt

# 3. Treinar o modelo
python train_model.py

# 4. Executar a API
uvicorn app:app --host 0.0.0.0 --port 8000 --reload

# 5. Em outro terminal, rodar os testes
python test_api.py
```

## 📡 Endpoints da API

### 1. `GET /` – Informações da API

```bash
curl http://localhost:8000/
```

Retorna nome da API, versão, status e quais endpoints principais estão disponíveis.

### 2. `GET /health` – Health Check

```bash
curl http://localhost:8000/health
```

Verifica se a API está saudável e se o modelo foi carregado.

### 3. `GET /model/info` – Informações do Modelo

```bash
curl http://localhost:8000/model/info
```

Retorna metadados do modelo (nome, versão, algoritmo, data de treinamento, etc.).

### 4. `POST /predict` – Predição Individual

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "Age": 35,
    "BusinessTravel": "Travel_Rarely",
    "DailyRate": 1102,
    "Department": "Research & Development",
    "DistanceFromHome": 10,
    "Education": 3,
    "EducationField": "Life Sciences",
    "EnvironmentSatisfaction": 3,
    "Gender": "Male",
    "HourlyRate": 65,
    "JobInvolvement": 3,
    "JobLevel": 2,
    "JobRole": "Research Scientist",
    "JobSatisfaction": 3,
    "MaritalStatus": "Married",
    "MonthlyIncome": 5000,
    "MonthlyRate": 15000,
    "NumCompaniesWorked": 2,
    "OverTime": "No",
    "PercentSalaryHike": 15,
    "PerformanceRating": 3,
    "RelationshipSatisfaction": 3,
    "StockOptionLevel": 1,
    "TotalWorkingYears": 10,
    "TrainingTimesLastYear": 2,
    "WorkLifeBalance": 3,
    "YearsAtCompany": 5,
    "YearsInCurrentRole": 3,
    "YearsSinceLastPromotion": 1,
    "YearsWithCurrManager": 3
  }'
```

### 5. `POST /predict/batch` – Predição em Lote

```bash
curl -X POST http://localhost:8000/predict/batch \
  -H "Content-Type: application/json" \
  -d '[
    {...},  # Funcionário 1
    {...},  # Funcionário 2
    {...}   # Funcionário 3
  ]'
```

## 📊 Exemplo de Resposta

### Predição Individual

```json
{
  "prediction": "Provável permanência",
  "probability": {
    "permanencia": 0.85,
    "saida": 0.15
  },
  "risk_level": "Baixo",
  "timestamp": "2024-01-15T10:30:00",
  "model_version": "1.0.0"
}
```

### Predição em Lote

```json
{
  "total_employees": 3,
  "high_risk_count": 1,
  "predictions": [
    {
      "employee_index": 0,
      "prediction": "Provável permanência",
      "probability": {
        "permanencia": 0.85,
        "saida": 0.15
      },
      "risk_level": "Baixo"
    }
  ],
  "timestamp": "2024-01-15T10:30:00"
}
```

## 💻 Cliente Python de Exemplo

Arquivo: `client_example.py`

Exemplo de uso básico:

```python
from client_example import AttritionAPIClient

client = AttritionAPIClient(base_url="http://localhost:8000")

# Verificar saúde
if not client.check_health():
    raise RuntimeError("API offline")

# Obter informações do modelo
info = client.get_model_info()
print(info)

# Predição individual
employee = {...}  # mesmo formato do exemplo de /predict
result = client.predict_single(employee)
print(result)

# Predição em lote
employees = [employee, {...}, {...}]
batch_result = client.predict_batch(employees)
print(batch_result)
```

## 📚 Documentação Interativa

Acesse a documentação interativa da API (Swagger UI):

* [http://localhost:8000/docs](http://localhost:8000/docs)

Documentação alternativa (ReDoc):

* [http://localhost:8000/redoc](http://localhost:8000/redoc)

## 🔍 Monitoramento (via Docker)

### Logs do Container

```bash
docker-compose logs -f attrition-api
```

### Acessar Shell do Container

```bash
docker-compose exec attrition-api /bin/bash
```

### Verificar Status

```bash
docker-compose ps
```

## 🧪 Testes

Execute o script de testes para validar todos os endpoints:

```bash
python test_api.py
```

## 🛠️ Desenvolvimento

### Adicionar Novas Features

1. Modifique o modelo `EmployeeData` em `app.py`.
2. Re-treine o modelo com `train_model.py`.
3. Rebuild da imagem Docker.
4. Teste as mudanças (localmente ou via `python test_api.py`).

### Atualizar o Modelo

1. Ajuste `train_model.py` (features, hiperparâmetros, etc.).
2. Rode `make train` para re-treinar.
3. Reinicie a API com `make stop && make run`.

## 📈 Performance

> Valores aproximados medidos em ambiente de desenvolvimento; ajuste conforme seu cenário.

* **Tempo de resposta médio**: < 100ms
* **Throughput**: ~100 req/s (single container)
* **Memória**: ~500MB
* **CPU**: < 1 core

## 🔒 Segurança

* CORS configurado (ajuste domínios em produção).
* Validação de entrada via Pydantic.
* Logs estruturados.
* Health checks configurados.
* 🔸 **Atenção**: a API não implementa autenticação por padrão. Para uso em produção, adicione algum mecanismo (API key, JWT, etc.).

## 🚢 Deploy em Produção

### Kubernetes (exemplo mínimo de Deployment)

> Exemplo ilustrativo – ajuste recursos, probes, secrets, policies, etc. para produção.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attrition-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: attrition-api
  template:
    metadata:
      labels:
        app: attrition-api
    spec:
      containers:
      - name: api
        image: attrition-api:latest
        ports:
        - containerPort: 8000
        env:
        - name: MODEL_PATH
          value: /app/model/attrition_model.pkl
```

### AWS ECS / Google Cloud Run / Azure Container Instances

* Build e push da imagem para um container registry.
* Configure o serviço com as variáveis de ambiente adequadas.
* Configure load balancer, auto-scaling e observabilidade conforme a plataforma.

## 📝 Licença

MIT License

## 👥 Contribuindo

1. Fork o projeto.
2. Crie sua feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`).
4. Push para a branch (`git push origin feature/AmazingFeature`).
5. Abra um Pull Request.

## 📧 Contato

Para dúvidas ou sugestões, abra uma issue no GitHub.

---

**Desenvolvido com ❤️ usando FastAPI, XGBoost e Docker**
