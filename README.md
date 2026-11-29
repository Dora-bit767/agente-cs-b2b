
# Agente de Customer Success B2B

## 1. Sobre o projeto

Projeto de desenvolvimento de um agente inteligente para apoiar operações de Customer Success em empresas SaaS.

O agente utiliza inteligência artificial para interpretar solicitações em linguagem natural e encaminhá-las para orientações gerais ou operações relacionadas às empresas e suas assinaturas.

## 2. Objetivos

- Responder dúvidas sobre Customer Success.
- Identificar a intenção das solicitações.
- Consultar empresas cadastradas.
- Consultar informações de assinaturas.
- Verificar condições para adição de créditos.
- Aplicar validações antes de executar operações.

## 3. Tecnologias utilizadas

- Python
- FastAPI
- LangChain
- LangGraph
- Groq
- Pydantic
- PostgreSQL
- Docker

## 4. Arquitetura do projeto

### Agent

Contém a lógica do agente:

- `graph.py`: fluxo de execução com LangGraph.
- `state.py`: estrutura de estado do agente.
- `tools.py`: ferramentas de consulta e operações.
- `intent.py`: classificação das intenções do usuário.
- `llm.py`: integração com o modelo de linguagem.
- `prompts/`: instruções de comportamento do agente.

### API

- `api/main.py`: disponibiliza os endpoints para interação com o agente.

## 5. Configuração

Crie um ambiente virtual Python:

```powershell
python -m venv .venv
```

Ative o ambiente:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```powershell
pip install -r requirements.txt
```

Configure as variáveis de ambiente utilizando o arquivo `.env.example` como referência.

Não compartilhe sua chave de API ou o arquivo `.env`.

## 6. Executar a API

Na raiz do projeto, execute:

```powershell
uvicorn api.main:app --reload --port 8000
```

Documentação interativa:

http://127.0.0.1:8000/docs

Verificação de saúde:

http://127.0.0.1:8000/health

## 7. Fluxo de funcionamento

O agente identifica a intenção da mensagem e encaminha a solicitação:

1. Orientações gerais de Customer Success.
2. Consulta de empresas e assinaturas.
3. Solicitações de adição de créditos.

As operações passam pelo fluxo de validação do LangGraph.

## 8. Limites e riscos

O agente possui limites de atuação para garantir a segurança das operações e evitar alterações indevidas nos dados das empresas.

### 8.1 Limites operacionais

- O agente pode consultar informações de empresas e suas assinaturas.
- A adição de créditos exige uma solicitação explícita, com quantidade e motivo informados.
- O limite máximo é de 3.000 créditos por operação.
- A adição de créditos somente pode ser realizada em assinaturas com status ATIVA.
- O agente não realiza alterações de planos ou exclusão de contas.

### 8.2 Tratamento de falhas e solicitações ambíguas

- Quando faltarem informações, como quantidade de créditos ou motivo da solicitação, o agente deverá pedir esclarecimentos antes de prosseguir.
- Quando a empresa não for encontrada ou não possuir uma assinatura válida, o agente deverá informar o problema.
- Se a assinatura estiver inativa, a operação de adição de créditos não deverá ser realizada.
- Em caso de falha de comunicação com a API SaaS, o agente deverá informar que não conseguiu concluir a operação.
- O agente não deverá afirmar que uma operação foi concluída sem receber a confirmação da API.

### 8.3 Riscos e medidas de segurança

Os principais riscos estão relacionados a solicitações incompletas, empresas não identificadas, assinaturas inativas e falhas de comunicação entre os sistemas.

Para reduzir esses riscos, o agente utiliza validações antes das operações, solicita informações adicionais quando necessário e respeita os limites definidos para cada operação.

## 9. Segurança

O agente possui validações para operações de adição de créditos, incluindo:

- Verificação da existência da empresa.
- Consulta da assinatura.
- Verificação do status da assinatura.
- Validação da quantidade solicitada.
- Limite máximo de 3.000 créditos por solicitação.
- Validação do motivo da operação.

O modelo de linguagem não executa diretamente alterações no banco de dados.

## 10. Instalação e execução

### 10.1 Pré-requisitos

- Python instalado.
- Docker e Docker Compose instalados.
- Git instalado.
- Acesso às configurações necessárias da API SaaS e do modelo de linguagem.

### 10.2 Inicialização da API SaaS

Abra um terminal PowerShell e acesse a pasta `api-saas`:

```powershell
cd C:\Users\conta\Documents\SCTEC_Agentes\api-saas
```

Inicie os serviços:

```powershell
docker compose up -d
```

Esse comando inicia o banco de dados PostgreSQL e a API SaaS.

### 10.3 Configuração do agente

Abra outro terminal PowerShell e acesse a pasta do projeto:

```powershell
cd C:\Users\conta\Documents\SCTEC_Agentes\agente-cs-b2b


Configure as variáveis de ambiente no arquivo `.env`, conforme o modelo de configuração do projeto.

### 10.4 Instalação das dependências

Ative o ambiente virtual:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```powershell
pip install -r requirements.txt
```

### 10.5 Execução da API do agente

Com o ambiente virtual ativado, execute:

```powershell
uvicorn api.main:app --reload --port 8000
```

A documentação interativa da API estará disponível em:

http://127.0.0.1:8000/docs

O endpoint principal para executar o agente é:

`POST /agent/executar`

### 10.6 Encerramento

Para encerrar os serviços da API SaaS, acesse a pasta `api-saas` e execute:

```powershell
docker compose down
```

## 11. Status do desenvolvimento

- [x] Estrutura inicial do projeto.
- [x] Ferramentas de consulta e operações.
- [x] Fluxo de validação com LangGraph.
- [x] Integração com Groq.
- [x] Classificação de intenções.
- [x] Integração com FastAPI.
- [x] Testes de orientação e consulta.
- [x] Testes de validação de solicitações incompletas.
- [ ] Revisão final da integração.
- [ ] Testes adicionais de segurança.
- [ ] Documentação final.

## 12. Exemplos de utilização da API

Endpoint:

`POST http://127.0.0.1:8000/agent/executar`

### Orientação geral

```json
{
  "mensagem": "Como reduzir o cancelamento de clientes SaaS?"
}
```

## 13. Evidências de testes da API

Os testes foram realizados por meio do Swagger, utilizando o endpoint `POST /agent/executar`.

### Cenário 1 — Atendimento geral

**Objetivo:** verificar se o agente consegue responder a uma dúvida geral relacionada a Customer Success.

**Requisição:**

```json
{
  "mensagem": "Como reduzir o cancelamento de clientes em uma plataforma SaaS?"
}
```

**Resposta recebida:**

- Tipo: `orientacao`
- Status: `sucesso`
- Resultado: o agente apresentou orientações sobre onboarding, adoção da plataforma, comunicação proativa, identificação de riscos, retenção e redução de churn.

### Cenário 2 — Consulta de assinatura

**Objetivo:** verificar se o agente consegue localizar uma empresa e consultar os dados de sua assinatura na API SaaS.

**Requisição:**

```json
{
  "mensagem": "Consulte a assinatura da Logística Sul."
}
```

**Resposta recebida:**

```json
{
  "tipo": "operacional",
  "status": "assinatura_consultada",
  "empresa": "Logística Sul",
  "resultado": "Plano: STARTER | Status: ATIVA | Saldo: 1200 créditos",
  "assinatura": {
    "id": 10,
    "empresa_id": 1,
    "plano": "STARTER",
    "status": "ATIVA",
    "saldo_creditos_api": 1200,
    "limite_usuarios": 10
  }
}
```

### Cenário 3 — Solicitação incompleta de adição de créditos

**Objetivo:** verificar se o agente solicita informações adicionais antes de executar uma operação de adição de créditos.

**Requisição:**

```json
{
  "mensagem": "Adicione créditos à Logística Sul."
}
```

**Resposta recebida:**

```json
{
  "tipo": "operacional",
  "status": "esclarecimento_necessario",
  "resultado": "Informe a quantidade de créditos e o motivo da solicitação."
}
```

### Resultado dos testes

Os testes demonstraram que o agente:

- Responde a perguntas gerais relacionadas a Customer Success.
- Consulta os dados de assinatura de uma empresa por meio da API SaaS.
- Solicita quantidade e motivo antes de prosseguir com uma solicitação incompleta de adição de créditos.

**Observação:** os testes apresentados comprovam a consulta de assinatura e a validação de uma solicitação incompleta. A execução de uma adição de créditos concluída com sucesso ainda precisa ser demonstrada.

