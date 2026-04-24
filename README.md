# Python React AI Classifier

Sistema de classificação de textos que utiliza Inteligência Artificial para identificar a categoria ou o sentimento de mensagens enviadas pelo usuário. O backend expõe uma API em FastAPI com um pipeline de predição treinado em Scikit-learn/TensorFlow, e o frontend em React + TypeScript consome essa API para exibir o resultado e o score de confiança da classificação.

## Objetivo
Resolver o problema de triagem e rotulagem automática de textos (ex.: tickets de suporte, avaliações de clientes, comentários em redes sociais), eliminando a necessidade de classificação manual e reduzindo o tempo de resposta em fluxos que dependem da categorização de mensagens.

## Stack
- Backend: Python + FastAPI
- Frontend: React + TypeScript
- Banco: SQLite (histórico de predições)
- Cloud: Docker / Docker Compose (pronto para deploy em qualquer provedor)
- Testes: Pytest (backend) e Vitest/React Testing Library (frontend)

## Arquitetura
- DDD
- CQRS
- SOLID
- Clean Architecture

## Funcionalidades
- Cadastro de novos textos para classificação
- Edição de textos submetidos
- Exclusão de registros do histórico
- Listagem de predições realizadas
- Filtros por categoria, sentimento e score
- Autenticação de usuários via JWT

## Como executar
```bash
docker-compose up -d
```

Após subir os containers:
- API: http://localhost:8000
- Frontend: http://localhost:3000
- Documentação da API (Swagger): http://localhost:8000/docs

## Prints
Adicionar imagens das telas.

## Aprendizados demonstrados
O projeto prova, do ponto de vista técnico:

- Construção de APIs modernas e performáticas com **FastAPI**
- Validação e tipagem forte de contratos com **Pydantic**
- Treinamento e serving de modelos de ML com **Scikit-learn** ou **TensorFlow**
- Implementação de um **pipeline de predição** reproduzível (pré-processamento, inferência e pós-processamento)
- Integração ponta a ponta com **React + TypeScript**
- **Formulário** de entrada de texto com exibição do resultado e do **score** de confiança
- **Boas práticas em IA**: separação entre treino e inferência, versionamento de modelo, tratamento de entradas e monitoramento do score
