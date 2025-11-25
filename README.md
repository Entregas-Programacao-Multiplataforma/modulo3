# Módulo 3 - Spring Cloud Function & Kafka Consumer

Este repositório contém uma aplicação Java desenvolvida com **Spring Boot** e **Spring Cloud Function**, configurada para atuar como um consumidor de mensagens Kafka.

## 🛠 Implementação

A aplicação foi construída utilizando:
- **Java 21**
- **Spring Boot 3.5.7**
- **Spring Cloud 2025.0.0**
- **Spring Cloud Stream Kafka Binder**

### Funcionalidade
O núcleo da aplicação é a classe `OrderFunction`, que expõe um `@Bean` do tipo `Consumer<Order>`.
- A aplicação se conecta a um tópico Kafka.
- Consome mensagens do tipo `Order`.
- Processa a mensagem (logando o conteúdo no console).

## 🚀 Como executar

O projeto inclui um arquivo `docker-compose.yaml` que orquestra toda a infraestrutura necessária (Zookeeper, Kafka e a própria aplicação).

### Pré-requisitos
- Docker e Docker Compose instalados.

### Passos
1. Na raiz do projeto, execute o comando:
   ```bash
   docker-compose up -d
   ```
2. O Docker Compose irá subir os seguintes serviços:
   - **zookeeper**: Gerenciador de cluster para o Kafka (porta 2181).
   - **kafka**: Broker de mensagens (porta 9092).
   - **mod3-app**: A aplicação Spring Boot, configurada para conectar-se ao container `kafka`.

Para verificar os logs da aplicação e ver o consumo de mensagens:
```bash
docker logs -f mod3-app
```

## 🔄 Pipeline CI/CD

O projeto conta com um workflow de Integração Contínua configurado via **GitHub Actions** em `.github/workflows/build-deploy.yaml`.

### Fluxo
O pipeline é acionado a cada `push` nas branches `main` ou `develop` e realiza os seguintes passos:
1. **Checkout**: Baixa o código fonte.
2. **Login no DockerHub**: Autentica no registry utilizando secrets configuradas (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`).
3. **Build**: Constrói a imagem Docker da aplicação (`modulo-3:latest`).
4. **Push**: Envia a imagem construída para o DockerHub.
