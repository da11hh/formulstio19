# Formulário Premium - Sistema de Qualificação de Leads + WhatsApp Dashboard

## 🎉 Status - PLATAFORMA DUPLA INTEGRADA (24 de outubro de 2025 - 14:42 UTC)

**2 Plataformas Funcionando em Harmonia! 🚀**

### ✅ Plataforma de Formulários (100% Preservada)
- ✅ Node.js 20 instalado e configurado
- ✅ Dependências instaladas com `--legacy-peer-deps`
- ✅ Banco de dados PostgreSQL provisionado e schema sincronizado
- ✅ Servidor Express + Vite rodando na porta 5000
- ✅ Frontend carregando perfeitamente com design premium roxo/dourado
- ✅ Vite configurado com `allowedHosts: true` (crítico para Replit)
- ✅ Workflow "Server" configurado (`npm run dev`)
- ✅ Deploy configurado para autoscale (build: `npm run build`, run: `npm start`)
- ✅ .gitignore criado para Node.js
- ✅ Drizzle config corrigido para usar `./shared/schema.ts`
- ✅ Todas as rotas funcionando (`/`, `/admin`, `/dashboard`, `/configuracoes`)

### 🆕 Plataforma WhatsApp (Integrada com Sucesso!)
- ✅ **Rota:** `/whatsapp` e `/whatsapp/settings`
- ✅ **Frontend:** Completo com Dashboard, Chat, Configurações
- ✅ **Backend:** 11 rotas API integradas em `server/routes.ts`
- ✅ **Banco:** Tabela `configurations_whatsapp` adicionada
- ✅ **Storage:** Funções de configuração integradas
- ✅ **Navegação:** Header com alternância Formulário ↔ WhatsApp
- ✅ **Modo Demo:** Conversas de exemplo funcionando
- ✅ **Evolution API:** Suporte completo para WhatsApp
- ✅ **Componentes:** 10 componentes WhatsApp + UI shadcn/ui
- ✅ **Zero Conflitos:** Ambas plataformas isoladas e funcionando

**Acesse as Plataformas:**
- 📋 **Formulários:** `/` (página inicial)
- 💬 **WhatsApp:** `/whatsapp` (dashboard WhatsApp)

## Visão Geral
Plataforma completa para criar formulários personalizados, qualificar clientes e gerenciar reuniões de negócios. Aplicação full-stack construída com Vite, React, TypeScript, Express e PostgreSQL.

## Tecnologias
- **Frontend**: Vite + React + TypeScript + shadcn/ui + Tailwind CSS + Wouter
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL (Neon) com Drizzle ORM
- **Estilo**: Tailwind CSS com componentes shadcn/ui + Design System Premium

## Design Premium Implementado
### Paleta de Cores Luxuosa
- **Roxo Profundo**: `#2D1B4E` (cor principal premium)
- **Azul Real**: `#1E40AF` e `#3B82F6` (destaques)
- **Dourado**: `#F5C842` (acentos de luxo)
- **Gradientes**: Múltiplos gradientes sutis para profundidade visual

### Efeitos Visuais Premium
- **Glassmorphism**: Backdrop blur (12-20px) em cards e sidebar
- **Sombras Luxuosas**: Box-shadows em múltiplas camadas com glow effects
- **Animações Suaves**: fadeIn, slideUp, scaleIn, glow (definidas em index.css)
- **Transições**: Hover effects em todos os elementos interativos

### Componentes Redesenhados
- **Botões**: Gradientes animados, sombras luminosas, hover effects
- **Cards**: Glassmorphism com bordas sutis e sombras profundas
- **Sidebar**: Design moderno com badges premium e indicadores de página ativa
- **Tipografia**: Hierarquia clara com títulos grandes e impactantes
- **Hero Sections**: Títulos gigantes com gradientes de texto (roxo para dourado)

## Estrutura do Projeto
```
├── client/               # Frontend React
│   ├── src/
│   │   ├── components/  # Componentes React
│   │   ├── pages/       # Páginas da aplicação
│   │   ├── lib/         # Utilitários e helpers
│   │   └── integrations/ # Integrações (Supabase)
├── server/              # Backend Express
│   ├── index.ts        # Servidor principal
│   ├── routes.ts       # Rotas da API
│   ├── db.ts           # Configuração do banco
│   └── storage.ts      # Camada de dados
├── shared/             
│   └── schema.ts       # Schema compartilhado (Drizzle)
└── supabase/           # Migrações do banco
```

## Configuração do Ambiente Replit

### Vite Configuration
O projeto está configurado para funcionar no ambiente proxy do Replit:
- `allowedHosts: true`: **CRÍTICO** - Permite TODOS os hosts do Replit (domínios dinâmicos)
- HMR configurado com WSS e porta 443
- Servidor rodando em `0.0.0.0:5000`
- Porta 5000 é obrigatória (única porta não bloqueada por firewall no Replit)

### Tailwind CSS Configuration
Configurado corretamente para compilar classes do Tailwind:
- Content paths ajustados para `./client/src/**/*.{ts,tsx,js,jsx}`
- Suporta todas as classes premium customizadas
- Compila automaticamente em modo desenvolvimento

### Banco de Dados
O projeto suporta dois modos de armazenamento:

**1. PostgreSQL do Replit (Padrão):**
- Variável de ambiente `DATABASE_URL` configurada automaticamente
- Tabelas criadas automaticamente com `npm run db:push`
- Usado para desenvolvimento e testes locais

**2. Supabase (Configurável - INTEGRAÇÃO AUTOMÁTICA):**
- Configure na página `/configuracoes` da aplicação
- Execute o SQL em `supabase-setup.sql` no SQL Editor do Supabase
- **A aplicação detecta automaticamente e usa o Supabase configurado**
- **NOVO**: Todos os dados são salvos automaticamente no Supabase quando configurado
- Formulários, respostas e templates são salvos diretamente nas tabelas do Supabase
- Se Supabase não estiver configurado, usa PostgreSQL local como fallback

**Tabelas do banco:**
- `forms`: Formulários criados
- `form_submissions`: Respostas dos formulários
- `form_templates`: Templates de design

### Instalação de Dependências
O projeto usa `--legacy-peer-deps` devido a conflitos entre `date-fns` v4 e `react-day-picker`:
```bash
npm install --legacy-peer-deps
```

## Desenvolvimento
```bash
npm run dev          # Inicia servidor de desenvolvimento (porta 5000)
npm run build        # Build para produção
npm run db:push      # Sincroniza schema com o banco
```

## Deploy
Configurado para deploy autoscale no Replit:
- Build: `npm run build`
- Run: `npm start` (NODE_ENV=production)

## Funcionalidades Principais
1. **Criar Formulários**: Interface drag-and-drop para criar formulários personalizados
2. **Sistema de Pontuação**: Qualificação de leads baseada em respostas
3. **Templates de Design**: Personalização visual completa
4. **Dashboard**: Análise de dados e submissões
5. **Compartilhamento**: Links públicos para formulários

## Notas Importantes
- Roteamento usa Wouter (não React Router)
- Supabase é usado apenas para storage de imagens (configuração stub no momento)
- A aplicação está em português brasileiro
- HMR pode ter pequenos delays devido ao ambiente de proxy

## Últimas Atualizações

**23 de outubro de 2025 - Página Final Dedicada com Editor Completo:**
- ✅ **Aba "Página Final" removida** do FormBuilderWithDesign para interface mais limpa
- ✅ **Página Dedicada /admin/paginas-final** criada (semelhante a "Ver Formulários")
- ✅ **Interface mais limpa**: Agora são apenas 3 abas (Perguntas | Design | Templates)
- ✅ **Editor Completo de Página Final** com:
  - 📷 **Upload de Logo** com preview e botão de remover
  - 🎯 **Alinhamento de Logo** (esquerda, centro, direita)
  - 🎨 **Cores** (primária, secundária, fundo, texto, ícones de sucesso/falha)
  - ✍️ **Tipografia** (fonte, tamanho do título, tamanho do texto)
  - 📏 **Espaçamento** (compacto, confortável, espaçoso)
  - 💬 **Conteúdo** (título, subtítulo, mensagens de sucesso/falha)
  - 🔗 **CTA** (texto e URL do botão)
  - ✨ **Pré-visualização em tempo real** (modo sucesso/falha)
- ✅ **Botão "Salvar Alterações"** para persistir configurações
- ✅ **Listagem de formulários** à esquerda para seleção rápida
- ✅ **Melhor UX**: Página dedicada profissional para gerenciar páginas finais

**Arquivos Modificados:**
- `client/src/types/form.ts`: Adicionado logo e logoAlign ao CompletionPageConfig
- `client/src/components/FormBuilderWithDesign.tsx`: Removida aba "Página Final", limpeza de imports
- `client/src/pages/Admin.tsx`: Removida modal, botão navega para /admin/paginas-final
- `client/src/pages/VerPaginasFinal.tsx`: Reescrita completa com editor full-featured
- `client/src/components/design/CompletionPageCustomizer.tsx`: Adicionado upload de logo e alinhamento

**22 de outubro de 2025 - Página de Configurações do Supabase:**
- ✅ **Página de Configurações Completa** implementada em `/configuracoes`
- ✅ **Context do Supabase** para gerenciar credenciais dinamicamente
- ✅ **Interface para configurar**:
  - URL do projeto Supabase
  - Chave anônima (anon key)
  - Botão "Testar Conexão" para validar credenciais
  - Botão "Salvar Configurações" (salva no localStorage)
  - Botão "Limpar" para remover configurações
- ✅ **Instruções integradas**:
  - Como encontrar as credenciais no painel Supabase
  - SQL completo para criar as tabelas necessárias
- ✅ **Cliente Supabase dinâmico** que usa credenciais configuradas ou fallback
- ✅ **Design premium** mantendo o estilo roxo/dourado da plataforma

**22 de outubro de 2025 - Navegação com Header de Páginas:**
- Criado header principal com navegação entre duas páginas principais
- **Página Formulário**: Contém toda a plataforma com sidebar e funcionalidades
- **Página WhatsApp**: Nova página (estrutura criada, pronta para conteúdo)
- Navegação funcionando perfeitamente entre as seções

## Data da Importação
24 de outubro de 2025 - Fresh GitHub Import para Replit (Latest - 13:30 UTC)

## 🎯 Preparação para Nova Plataforma (24 de outubro de 2025 - 13:45 UTC)
A plataforma de formulários foi **100% preservada** e a página WhatsApp foi preparada para receber uma nova plataforma.

### Documentação Criada
1. **🚀_COMECE_AQUI.md** - Visão geral e início rápido
2. **LEIA-ME_INTEGRACAO.md** - Guia rápido de integração (10 min)
3. **EXEMPLO_INTEGRACAO_PRATICA.md** - Exemplo completo com código
4. **GUIA_PRESERVACAO_E_INTEGRACAO.md** - Guia detalhado (30+ páginas)
5. **CHECKLIST_FINAL.md** - Checklist de verificação

### Arquivos Preparados
- ✅ `client/src/pages/WhatsApp.tsx` - Preparado com instruções
- ✅ Rota `/whatsapp` isolada e funcional
- ✅ Header com navegação Formulário ↔ WhatsApp
- ✅ Documentação completa em português

### Garantias de Preservação
- ✅ Todas as rotas da plataforma de formulários preservadas
- ✅ Banco de dados não será afetado (tabelas isoladas)
- ✅ APIs não serão afetadas (rotas isoladas)
- ✅ Design e funcionalidades mantidos 100%

### Próximo Passo
Aguardando os arquivos da nova plataforma para integração na página WhatsApp.

## Status - Importação Replit Concluída ✅
**Data da última importação:** 24 de outubro de 2025 - 13:30 UTC (Fresh GitHub Clone)
✅ Node.js 20 instalado e configurado
✅ Configuração completa para Replit
✅ Dependências instaladas com --legacy-peer-deps (npm install)
✅ Servidor rodando na porta 5000
✅ Banco de dados PostgreSQL conectado (DATABASE_URL configurado automaticamente)
✅ Schema do banco sincronizado (npm run db:push)
✅ 4 Templates padrão inseridos no banco de dados com sucesso:
   - Template Moderno Azul (Inter, tons azuis)
   - Template Roxo Premium (Poppins, roxo/dourado)
   - Template Verde Natureza (Roboto, tons verdes)
   - Template Laranja Vibrante (Montserrat, tons laranja)
✅ Frontend funcionando com componentes shadcn/ui
✅ Workflow configurado: `npm run dev` na porta 5000
✅ Deploy configurado para autoscale (build: npm run build, run: npm start)
✅ .gitignore criado para Node.js com exclusões apropriadas
✅ Production mode implementado (server/index.ts detecta NODE_ENV)
✅ allowedHosts: true configurado no vite.config.ts (crítico para Replit)
✅ Aplicação testada e funcionando perfeitamente
✅ Design premium roxo/dourado carregado corretamente
✅ Vite conectado e funcionando (HMR desabilitado conforme configuração)
✅ Todas as páginas acessíveis (Início, Criar formulário, Ver formulários, Dashboard, Configurações, WhatsApp)
✅ API de templates funcionando (/api/templates retornando 4 templates)
✅ Preview em tempo real funcionando no form builder

## Notas da Configuração Replit

### 🔧 CORREÇÃO CRÍTICA - Bus Error com SWC Plugin (24 de outubro de 2025)
**Problema:** O servidor falhava com "Bus error (core dumped)" (exit code 135) ao iniciar  
**Causa:** O plugin `@vitejs/plugin-react-swc` causava um bus error no ambiente Replit  
**Solução Aplicada:**
```typescript
// vite.config.ts - ALTERAÇÃO OBRIGATÓRIA
import react from "@vitejs/plugin-react"; // ← Usar plugin regular, NÃO o SWC
// ANTES: import react from "@vitejs/plugin-react-swc"; ❌
```

O plugin SWC (que usa Rust internamente) causa problemas de compatibilidade no ambiente Replit. Mudamos para o plugin React padrão que usa Babel, e agora tudo funciona perfeitamente. A performance é ligeiramente menor, mas o app é totalmente funcional.

**Pacotes instalados:**
- ✅ `@vitejs/plugin-react` (plugin regular Babel)
- ❌ `@vitejs/plugin-react-swc` (removido devido ao bus error)

### ⚠️ CORREÇÃO CRÍTICA - "Blocked request"
**Problema:** Vite bloqueia requisições com erro "This host is not allowed"
**Solução Permanente Aplicada:**
```typescript
// vite.config.ts - NUNCA REMOVER allowedHosts!
server: {
  host: "0.0.0.0",
  port: 5000,
  allowedHosts: true,  // ← ESSENCIAL! Permite todos os domínios dinâmicos do Replit
  hmr: { clientPort: 443, protocol: 'wss' }
}
```
Esta configuração `allowedHosts: true` é **OBRIGATÓRIA** porque o Replit usa domínios dinâmicos que mudam a cada deploy/export. Sem isso, você verá erros de "Blocked request".

### Outras Configurações
- Vite configurado para `host: "0.0.0.0"` e `port: 5000`
- HMR configurado com WSS na porta 443
- DATABASE_URL configurado com certificados auto-assinados aceitos (`pipelineTLS: false`)
- Instalação de dependências requer `--legacy-peer-deps` devido a conflitos de versão do date-fns
- Workflow configurado para `npm run dev` na porta 5000

### 🔧 Correção de Upload de Logo
**Problema:** Erro ENOENT ao fazer upload de logo - pasta não existia  
**Solução Aplicada em server/routes.ts:**
```typescript
import fs from "fs";

const uploadsDir = path.join(__dirname, "..", "client", "public", "uploads", "logos");
if (!fs.existsSync(uploadsDir)) {
  fs.mkdirSync(uploadsDir, { recursive: true });
}
```
A pasta agora é criada automaticamente ao iniciar o servidor, garantindo que uploads funcionem sem erros.

### 🎨 Campos de Input para Códigos de Cores
**Melhoria:** Adicionados campos de texto editáveis para códigos de cores  
**Localização:** client/src/components/design/ColorPicker.tsx  
**Funcionalidade:**
- Cada seletor de cor agora tem um campo de input ao lado do botão visual
- Você pode digitar ou colar códigos HSL diretamente (ex: `hsl(221, 83%, 53%)`)
- Facilita copiar e aplicar a mesma cor em múltiplos campos
- Sincronização bidirecional: mudanças no seletor visual atualizam o input e vice-versa
- Validação automática do formato HSL

### 📋 Templates Prontos - Fresh Import (22 de outubro de 2025)
**Status:** Templates inseridos com sucesso no banco de dados PostgreSQL

**Templates Disponíveis:**
1. ✅ **Template Moderno Azul** - Design profissional com tons de azul (Inter)
2. ✅ **Template Roxo Premium** - Design luxuoso com paleta roxa e dourada (Poppins)
3. ✅ **Template Verde Natureza** - Design clean com tons de verde (Roboto)
4. ✅ **Template Laranja Vibrante** - Design energético com tons de laranja (Montserrat)

**Como Usar:**
1. Acesse a página "Criar formulário" (`/admin`)
2. Clique na aba **"Templates"** (ao lado de "Perguntas" e "Design")
3. Escolha um dos 4 templates disponíveis
4. Clique em "Usar Template" para aplicar o design e perguntas prontas

**API Endpoint:** `GET /api/templates` - Funcionando perfeitamente ✅

Todos os templates incluem:
- Configuração completa de design (cores, tipografia, espaçamento)
- Perguntas prontas com sistema de pontuação
- Podem ser aplicados na aba "Templates" ao criar um formulário


## 🔌 Como Conectar seu Supabase

### Passo 1: Criar Projeto no Supabase
1. Acesse [https://supabase.com](https://supabase.com)
2. Crie uma conta (se ainda não tiver)
3. Clique em "New Project"
4. Escolha um nome, senha e região
5. Aguarde o projeto ser criado (~2 minutos)

### Passo 2: Criar as Tabelas
1. No dashboard do Supabase, vá em **SQL Editor** (menu lateral)
2. Clique em **New Query**
3. Copie todo o conteúdo do arquivo `supabase-setup.sql` (na raiz do projeto)
4. Cole no SQL Editor
5. Clique em **Run** (ou Ctrl+Enter)
6. Verifique se apareceu "Success" - as tabelas foram criadas!

### Passo 3: Pegar suas Credenciais
1. No dashboard do Supabase, vá em **Settings → API** (menu lateral)
2. Copie a **Project URL** (algo como `https://xyzcompany.supabase.co`)
3. Copie a **anon public** key (uma string JWT longa começando com `eyJ...`)

### Passo 4: Configurar na Aplicação
1. Na aplicação, clique no ícone de **Configurações** (⚙️) no menu lateral
2. Ou acesse diretamente: `/configuracoes`
3. Cole a **Project URL** no primeiro campo
4. Cole a **anon public key** no segundo campo
5. Clique em **Testar Conexão** para verificar se está funcionando
6. Se aparecer "✓ Conexão estabelecida com sucesso!", clique em **Salvar Configurações**

### Passo 5: Pronto!
Agora todos os dados serão salvos no seu Supabase! 🎉

### Verificar se está Funcionando
1. Crie um formulário na aplicação
2. No Supabase, vá em **Table Editor** → **forms**
3. Você deve ver o formulário que criou aparecendo na tabela

### Trocar de Volta para PostgreSQL Local
Se quiser voltar a usar o banco de dados local do Replit:
1. Vá em Configurações
2. Clique no botão **Limpar**
3. A aplicação voltará a usar o PostgreSQL local

### Tabelas Criadas
- **forms**: Armazena os formulários criados
- **form_submissions**: Armazena as respostas dos usuários
- **form_templates**: Armazena templates de design prontos

### Solução de Problemas

**❌ "Erro: relation does not exist"**
→ Você não executou o SQL. Volte ao Passo 2 e execute `supabase-setup.sql`

**❌ "Erro: Invalid JWT"**
→ Você copiou a chave errada. Use a **anon public** key, não a service_role

**❌ "Erro: Failed to fetch"**
→ Verifique se a URL está correta e começa com `https://`

**❌ "Conexão OK, mas tabelas não encontradas"**
→ Execute o arquivo `supabase-setup.sql` no SQL Editor do Supabase

## Últimas Atualizações - 23 de outubro de 2025

### 🐛 CORREÇÃO CRÍTICA: Form Submissions no Supabase
**Data:** 23 de outubro de 2025 - 22:44 UTC

**Problema Identificado:**
Quando um usuário anônimo preenchia um formulário público, os dados **NÃO** eram salvos no Supabase, mesmo com o Supabase configurado. Isso ocorria porque:

1. O `PublicForm.tsx` usava a função `apiRequest()` do `queryClient.ts` para enviar submissões
2. A função `apiRequest()` não incluía os headers `x-supabase-url` e `x-supabase-key`
3. O servidor backend verificava esses headers para decidir se salvava no Supabase ou PostgreSQL local
4. Sem os headers, as submissões sempre iam para o PostgreSQL local

**Solução Aplicada:**
✅ Modificada a função `apiRequest()` em `client/src/lib/queryClient.ts` para:
- Buscar credenciais do Supabase do `localStorage` automaticamente
- Adicionar headers `x-supabase-url` e `x-supabase-key` em TODAS as requisições quando Supabase estiver configurado
- Logs de console para debug (`🔑 [apiRequest] Enviando credenciais Supabase nos headers`)

**Arquivo Modificado:**
- `client/src/lib/queryClient.ts` - Adicionada função `getSupabaseConfig()` e lógica para incluir headers automaticamente

**Resultado:**
Agora, quando o Supabase está configurado:
1. ✅ Criar formulário → Salva no Supabase
2. ✅ Preencher formulário público → Salva submissão no Supabase
3. ✅ Ver formulários → Busca do Supabase
4. ✅ Ver submissões → Busca do Supabase
5. ✅ Fallback automático para PostgreSQL local se Supabase não estiver configurado

**Como Testar:**
1. Configure suas credenciais do Supabase em `/configuracoes`
2. Crie um formulário de teste
3. Abra o link público do formulário (em uma janela anônima/privada)
4. Preencha e envie o formulário
5. Verifique no Supabase (Table Editor → form_submissions) - a submissão deve aparecer!

---

### 🎨 PERSONALIZAÇÃO DE PÁGINA FINAL - Nova Funcionalidade
**Data:** 23 de outubro de 2025

**Funcionalidade Implementada:**
Agora você pode personalizar completamente a página que aparece quando o usuário completa o formulário!

**Nova Aba "Página Final" no Form Builder:**
Adicionada uma 4ª aba ao lado de "Perguntas", "Design" e "Templates" que permite configurar:

1. **Configurações Gerais:**
   - Título da página (ex: "Obrigado!", "Parabéns!")
   - Subtítulo opcional
   - Mensagem personalizada para candidatos qualificados
   - Mensagem personalizada para candidatos não qualificados

2. **Elementos Visuais:**
   - Toggle para mostrar/ocultar pontuação total
   - Toggle para mostrar/ocultar badge do nível de qualificação
   - Cores customizadas para ícones de sucesso/falha

3. **Chamada para Ação (CTA):**
   - Texto do botão (ex: "Agendar Reunião", "Falar com Vendas")
   - URL de redirecionamento
   - O botão aparece automaticamente ao final da página

4. **Conteúdo Adicional:**
   - Campo de HTML/texto customizado
   - Exibido abaixo da mensagem principal
   - Ideal para adicionar informações extras, links, etc.

**Implementação Técnica:**
- ✅ Novo campo `completion_page_config` (jsonb) no banco de dados
- ✅ Interface TypeScript `CompletionPageConfig` em tipos
- ✅ Componente `CompletionPageCustomizer` com UI completa
- ✅ 4 abas no FormBuilderWithDesign (Perguntas | Design | Página Final | Templates)
- ✅ Estado gerenciado no Admin.tsx
- ✅ PublicForm.tsx usa configurações personalizadas ao mostrar resultado
- ✅ Valores padrão aplicados automaticamente para formulários sem configuração

**Como Usar:**
1. Acesse "Criar formulário" no menu
2. Configure suas perguntas e design normalmente
3. Clique na aba **"Página Final"** (3ª aba)
4. Personalize título, mensagens, elementos visuais e CTA
5. Salve o formulário
6. A página final personalizada será exibida automaticamente após envio

**Compatibilidade:**
- Formulários antigos continuam funcionando com valores padrão
- Cada formulário tem sua própria configuração de página final independente

## Últimas Atualizações - 22 de outubro de 2025

### 🚀 INTEGRAÇÃO AUTOMÁTICA COM SUPABASE IMPLEMENTADA
**Data:** 22 de outubro de 2025

**O que mudou:**
- ✅ **Detecção Automática do Supabase**: A aplicação agora detecta automaticamente se o Supabase está configurado
- ✅ **Salvamento Automático**: Quando você configura o Supabase em `/configuracoes`, TODOS os dados passam a ser salvos automaticamente no Supabase
- ✅ **Formulários**: Criados e editados diretamente na tabela `forms` do Supabase
- ✅ **Respostas**: Submissões salvas diretamente na tabela `form_submissions` do Supabase
- ✅ **Templates**: Templates salvos diretamente na tabela `form_templates` do Supabase
- ✅ **Fallback Inteligente**: Se Supabase não estiver configurado, usa PostgreSQL local automaticamente

**Como funciona:**
1. Configure suas credenciais do Supabase em `/configuracoes`
2. Execute o SQL do arquivo `supabase-setup.sql` no seu projeto Supabase
3. **Pronto!** A partir desse momento, tudo é salvo no Supabase automaticamente
4. Para voltar ao PostgreSQL local, basta limpar as configurações

**Arquivo modificado:** `client/src/lib/api.ts` - agora verifica automaticamente se Supabase está configurado e roteia os dados corretamente

**Teste se está funcionando:**
1. Vá em Configurações e configure suas credenciais do Supabase
2. Crie um formulário de teste
3. Verifique no Supabase (Table Editor → forms) se o formulário aparece lá
4. Preencha o formulário publicamente
5. Verifique no Supabase (Table Editor → form_submissions) se a resposta aparece

## Avisos
- **HMR DESABILITADO**: O Hot Module Replacement foi desabilitado porque causava recarregamentos constantes no Replit
- Para ver mudanças no código, você precisa recarregar a página manualmente (F5)
- Em produção, o servidor usa `serveStatic()` automaticamente quando NODE_ENV=production
- Dependências instaladas com `npm install --legacy-peer-deps` devido a conflitos do date-fns v4
