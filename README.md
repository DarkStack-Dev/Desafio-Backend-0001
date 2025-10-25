# 🎯 Desafio Técnico: Sistema de Enquetes em Realtime

Bem-vindo ao desafio técnico para desenvolvedores backend! Este projeto foi criado para avaliar suas habilidades em desenvolvimento de APIs RESTful, arquitetura de software e boas práticas de programação.

## 📋 Sobre o Desafio

Você deverá construir uma **API RESTful completa** para gerenciar enquetes (polls) em tempo real. O sistema permitirá que os usuários criem enquetes com múltiplas opções de resposta e acompanhem a votação acontecendo em tempo real, sem necessidade de recarregar a página.

## 🗄️ Modelagem do Banco de Dados

O sistema deve trabalhar com duas tabelas principais:

### Tabela: `polls`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | UUID | Identificador único da enquete |
| `question` | VARCHAR | Pergunta da enquete |
| `status` | VARCHAR | Status atual da enquete |
| `start_date` | TIMESTAMP | Data e hora de início |
| `end_date` | TIMESTAMP | Data e hora de término |

### Tabela: `options`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | UUID | Identificador único da opção |
| `poll_id` | UUID | Referência à enquete (FK) |
| `text` | VARCHAR | Texto da opção de resposta |
| `votes` | NUMBER | Contador de votos |

**Relacionamento:** Uma enquete (`poll`) pode ter múltiplas opções (`options`) - relação 1:N

## ✅ Requisitos Funcionais

Sua API deve implementar os seguintes endpoints e funcionalidades:

1. **Criar uma enquete** 
   - Endpoint para criar nova enquete com pergunta e múltiplas opções
   - Validação de dados de entrada

2. **Editar uma enquete**
   - Endpoint para atualizar enquete existente
   - Regra: não pode editar enquetes já iniciadas

3. **Excluir uma enquete**
   - Endpoint para remover uma enquete do sistema
   - Considere o que fazer com os votos relacionados

4. **Listar todas as enquetes**
   - Endpoint para retornar lista paginada de enquetes
   - Incluir informações básicas e contagem de votos

5. **Filtrar enquetes por status**
   - Endpoint para buscar enquetes com status específico
   - Suporte para os status: não iniciado, iniciado, em andamento, finalizado

6. **Adicionar opções de resposta**
   - Sistema deve permitir número ilimitado de opções
   - Mínimo de 3 opções por enquete

7. **Atualização em tempo real**
   - Implementar mecanismo para atualizar contagem de votos sem refresh
   - Sugestão: usar WebSockets ou Server-Sent Events (SSE)

8. **Testes automatizados**
   - Implementar testes unitários para todos os controllers
   - Cobertura mínima recomendada: 70%

## 📋 Regras de Negócio

Implemente as seguintes regras em sua aplicação:

1. ✅ Toda enquete **deve ter uma pergunta** obrigatória
2. ✅ Toda enquete **deve ter data de início e data de término**
3. ✅ Uma enquete pode ter os seguintes status:
   - `não iniciado`: enquete criada mas não começou
   - `iniciado`: enquete dentro do período de votação
   - `em andamento`: sinônimo de iniciado (use um ou outro)
   - `finalizado`: enquete encerrada
4. ✅ Toda enquete **deve ter no mínimo 3 opções** de resposta
5. ⚠️ Uma enquete **não pode ser editada depois de iniciar** (importante!)

## ⚙️ Stack Tecnológica Obrigatória

Utilize as seguintes tecnologias no desenvolvimento do projeto:

### Backend
- **Node.js** - Runtime JavaScript
- **TypeScript** - Tipagem estática para JavaScript
- **Express** - Framework web minimalista

### Banco de Dados
- **PostgreSQL** - Banco de dados relacional
- **Prisma** - ORM moderno para TypeScript/Node.js

### Ferramentas
- **Docker** - Containerização da aplicação
- **Zod** - Validação de schemas e dados
- **Swagger** - Documentação interativa da API
- **Jest** - Framework de testes

## 🌟 Diferenciais (Bônus)

Quer se destacar? Considere implementar:

- 🔐 **Autenticação JWT**: Sistema de login e proteção de rotas
- 📱 **WebSockets**: Implementação de atualização realtime mais robusta
- ⚡ **Cache com Redis**: Melhorar performance de consultas frequentes
- 📊 **Dashboard Analytics**: Visualização de estatísticas das enquetes
- 🔄 **CI/CD Pipeline**: GitHub Actions para testes e deploy automatizados
- 🎨 **Interface Frontend**: Cliente React/Vue para consumir a API

## 📦 Como Entregar

1. **Crie um repositório público no GitHub**
   - Fork este repositório ou crie um novo
   - Use um nome descritivo (ex: `enquetes-realtime-api`)

2. **Desenvolva a solução**
   - Commits claros e descritivos
   - Código limpo e bem organizado
   - Siga os padrões de projeto (SOLID, Clean Code)

3. **Documente tudo no README**
   - Instruções claras de como rodar o projeto
   - Descrição dos endpoints da API
   - Decisões técnicas e arquiteturais
   - Diagramas (se aplicável)

4. **Teste sua aplicação**
   - Todos os testes devem passar
   - Aplicação deve funcionar via Docker
   - Inclua arquivo `docker-compose.yml`

## 🚀 Como Rodar o Projeto (Exemplo)

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/seu-projeto.git

# Entre no diretório
cd seu-projeto

# Suba os containers
docker-compose up -d

# Acesse a documentação
http://localhost:3000/api-docs
```

## 📚 Recursos Úteis

### Documentação Oficial
- [Node.js](https://nodejs.org/)
- [TypeScript](https://www.typescriptlang.com/)
- [Express](https://expressjs.com/)
- [Prisma](https://www.prisma.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [Docker](https://www.docker.com/)
- [Jest](https://jestjs.io/)
- [Zod](https://zod.dev/)
- [Swagger](https://swagger.io/)

### Tutoriais Recomendados
- [REST API Design Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [Testing Node.js with Jest](https://jestjs.io/docs/getting-started)
- [WebSockets vs Server-Sent Events](https://ably.com/topic/websockets-vs-sse)

## 🎯 Critérios de Avaliação

Seu projeto será avaliado com base em:

1. **Funcionalidade** (30%)
   - Todos os requisitos implementados
   - Aplicação funcionando corretamente

2. **Qualidade do Código** (25%)
   - Organização e estrutura do projeto
   - Padrões de projeto aplicados
   - Código limpo e legível

3. **Testes** (20%)
   - Cobertura de testes
   - Qualidade dos testes escritos

4. **Documentação** (15%)
   - README completo e claro
   - Documentação da API (Swagger)
   - Comentários no código quando necessário

5. **Extras** (10%)
   - Implementação de features bônus
   - Criatividade na solução
   - Performance da aplicação

## 💡 Dicas para Iniciantes

- 🎓 **Estude antes de começar**: Familiarize-se com todas as tecnologias
- 🗺️ **Planeje primeiro**: Desenhe a arquitetura antes de codar
- 🏃 **Comece simples**: Implemente o básico primeiro, depois adicione features
- 🧪 **Teste constantemente**: Não deixe testes para o final
- 📝 **Documente enquanto desenvolve**: Fica mais fácil que documentar tudo no fim
- 🔍 **Use o GitHub**: Commits pequenos e frequentes são melhores
- 💬 **Peça ajuda**: Não tenha medo de consultar documentação e comunidades

## ❓ Dúvidas?

Se tiver alguma dúvida sobre o desafio:

1. Revise este README completamente
2. Consulte a documentação das tecnologias
3. Procure por exemplos similares no GitHub
4. Abra uma issue neste repositório

## 📄 Licença

Este desafio é de código aberto e pode ser usado livremente para fins educacionais.

---

**Boa sorte e bom código!** 💻✨

Feito com ❤️ por [DarkStack Dev](https://github.com/DarkStack-Dev)
