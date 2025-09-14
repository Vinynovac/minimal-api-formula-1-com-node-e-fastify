# 🏎 Minimal API da Fórmula 1 com Node.js e Fastify

[![Node.js](https://img.shields.io/badge/Node.js-18.x-green?logo=node.js)](https://nodejs.org/)
[![Fastify](https://img.shields.io/badge/Fastify-v4.0.0-blue?logo=fastify)](https://www.fastify.io/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![NPM Version](https://img.shields.io/npm/v/npm?color=blue)](https://www.npmjs.com/)

Bem-vindo à **Minimal API da Fórmula 1**, um projeto desenvolvido com **Node.js** e **Fastify** para fornecer dados básicos sobre **equipes, pilotos e circuitos de Fórmula 1**. Esta aplicação é um exemplo de **Minimal API**, focada em fornecer apenas o essencial para consumo de dados, sem a complexidade de frameworks mais robustos.

---

## 📝 Sobre o Projeto

Uma **Minimal API** é uma API direta e eficiente, ideal para cenários em que a simplicidade e o desempenho são essenciais.  
Neste projeto, utilizamos **Fastify**, um framework web para Node.js conhecido por seu alto desempenho e baixa sobrecarga, demonstrando como criar uma API mínima com rotas simples para acessar informações de Fórmula 1.

- Estrutura leve e modular.  
- Rotas claras e bem definidas.  
- Perfeita para aprendizado, protótipos ou integração rápida com front-ends.

---

## 🛠️ Instalação e Uso

### Pré-requisitos

- Node.js v14 ou superior  
- npm v6 ou superior  

### Passos para Instalação

1. **Clone o repositório:**

```bash
git clone https://github.com/Vinynovac/minimal-api-formula-1-com-node-e-fastify.git
cd minimal-api-formula-1-com-node-e-fastify

🛣️ Rotas Disponíveis
Método	Rota	Descrição
GET	/	Mensagem de boas-vindas
GET	/teams	Lista todas as equipes de Fórmula 1
GET	/drivers	Lista todos os pilotos de Fórmula 1
GET	/drivers/:id	Retorna detalhes de um piloto pelo ID
GET	/circuits	Lista todos os circuitos de Fórmula 1

Exemplo de teste rápido usando curl:

curl http://localhost:3333/drivers

📜 Scripts Disponíveis
Script	Descrição
dist	Compila TypeScript para JavaScript
start:dev	Inicia o servidor em modo desenvolvimento, usando variáveis do .env
start:watch	Inicia o servidor em modo desenvolvimento com monitoramento de arquivos
start:dist	Compila o código e inicia o servidor com a versão compilada
🔧 Tecnologias

Node.js - Ambiente de execução do JavaScript no servidor.

Fastify - Framework web rápido e eficiente.

TypeScript - Tipagem estática e segurança no desenvolvimento.

ESLint/Prettier (opcional) - Boas práticas e padronização de código.

💡 Contribuição

Contribuições são bem-vindas!

Fork este repositório

Crie uma branch: git checkout -b minha-feature

Faça suas alterações e commit: git commit -m "Minha feature"

Envie para o repositório remoto: git push origin minha-feature

Abra um Pull Request

📄 Licença

Este projeto está licenciado sob a MIT License. Veja o arquivo LICENSE
 para mais detalhes.