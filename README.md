# 📋 Sistema de Gerenciamento de Tarefas

Sistema completo de gerenciamento de tarefas com interface responsiva e persistência de dados no navegador.

## ✨ Funcionalidades

- ✅ Criar, editar e excluir tarefas
- 📊 Dashboard com estatísticas em tempo real
- 🎯 Categorização por área e sequência
- 💾 Salvamento automático no navegador
- 📱 Interface responsiva para mobile
- ☑️ Checkbox para marcar tarefas concluídas

## 🚀 Como fazer deploy no Vercel

### Opção 1: Deploy via GitHub (Recomendado)

1. **Crie um repositório no GitHub:**
   - Acesse https://github.com/new
   - Nomeie seu repositório (ex: `gerenciamento-tarefas`)
   - Deixe como público ou privado
   - Clique em "Create repository"

2. **Faça upload dos arquivos:**
   - Baixe todos os arquivos deste projeto
   - No GitHub, clique em "uploading an existing file"
   - Arraste os arquivos: `index.html`, `vercel.json`, `package.json`, `README.md`
   - Clique em "Commit changes"

3. **Deploy no Vercel:**
   - Acesse https://vercel.com
   - Faça login com sua conta GitHub
   - Clique em "Add New..." → "Project"
   - Selecione seu repositório `gerenciamento-tarefas`
   - Clique em "Deploy"
   - Aguarde alguns segundos e pronto! 🎉

### Opção 2: Deploy via Vercel CLI

1. **Instale o Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Na pasta do projeto, execute:**
   ```bash
   vercel login
   vercel --prod
   ```

3. **Siga as instruções no terminal**

### Opção 3: Deploy via Interface Web (Mais Simples)

1. **Acesse https://vercel.com**
2. **Faça login ou crie uma conta**
3. **Clique em "Add New..." → "Project"**
4. **Escolha "Deploy from template" ou "Import Git Repository"**
5. **Se não tiver repositório, use a opção de upload:**
   - Crie um arquivo .zip com todos os arquivos
   - Faça upload na Vercel
   - Configure e faça deploy

## 📁 Estrutura de Arquivos

```
gerenciamento-tarefas/
│
├── index.html          # Aplicação principal
├── vercel.json         # Configuração do Vercel
├── package.json        # Informações do projeto
└── README.md          # Este arquivo
```

## 🔧 Tecnologias Utilizadas

- HTML5
- CSS3 (Flexbox & Grid)
- JavaScript Vanilla
- LocalStorage API

## 💡 Como Usar

1. **Adicionar Tarefa:** Clique no botão "Nova Tarefa"
2. **Editar:** Clique no ícone de lápis (✏️)
3. **Excluir:** Clique no ícone de lixeira (🗑️)
4. **Concluir:** Marque o checkbox ao lado da tarefa
5. **Organizar:** Use o campo "Sequência" para ordenar

## 📱 Responsividade

O sistema se adapta automaticamente para:
- 🖥️ Desktop (1024px+)
- 📱 Tablet (768px - 1023px)
- 📱 Mobile (até 767px)

## 🔒 Privacidade

Todos os dados são armazenados localmente no seu navegador (LocalStorage). Nenhuma informação é enviada para servidores externos.

## 📝 Licença

MIT License - Livre para uso pessoal e comercial

---

Desenvolvido com ❤️ para gerenciamento eficiente de tarefas
