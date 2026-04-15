# Como publicar no GitHub Pages — Passo a passo

## O que você vai precisar
- Conta gratuita no GitHub (github.com)
- Os arquivos desta pasta

---

## Passo 1 — Criar conta no GitHub

1. Acesse **github.com**
2. Clique em **Sign up**
3. Preencha e-mail, senha e nome de usuário
4. Confirme o e-mail

---

## Passo 2 — Criar o repositório

1. Após fazer login, clique no botão **"+"** no canto superior direito
2. Selecione **"New repository"**
3. Preencha:
   - **Repository name:** `agente-pop-medmais`
   - **Description:** `Agente Gerador de POP — Med+ Group`
   - Marque **Public** (necessário para o GitHub Pages gratuito)
   - Marque **Add a README file** — NÃO marque (vamos subir o nosso)
4. Clique em **Create repository**

---

## Passo 3 — Fazer upload dos arquivos

1. Na página do repositório recém-criado, clique em **"uploading an existing file"**
   (ou arraste os arquivos para a área indicada)

2. Selecione **todos estes arquivos de uma vez:**
   - `index.html`
   - `README.md`
   - `_config.yml`
   - `.gitignore`

3. Na área **"Commit changes"** (parte de baixo da página):
   - Deixe a mensagem padrão ou escreva: `Publicação inicial do Agente POP`
   - Clique em **Commit changes**

---

## Passo 4 — Ativar o GitHub Pages

1. No repositório, clique em **Settings** (aba no topo)
2. No menu lateral esquerdo, clique em **Pages**
3. Em **"Branch"**, selecione:
   - Branch: **main**
   - Pasta: **/ (root)**
4. Clique em **Save**
5. Aguarde ~1 minuto

---

## Passo 5 — Acessar e compartilhar

Após salvar, o GitHub mostrará a URL pública:

```
https://SEU-USUARIO.github.io/agente-pop-medmais/
```

Copie essa URL e envie para os colaboradores pelo WhatsApp, Teams ou e-mail.

---

## Para atualizar a ferramenta no futuro

1. Acesse o repositório no GitHub
2. Clique no arquivo `index.html`
3. Clique no ícone de lápis (**Edit**)
4. Cole o novo conteúdo
5. Clique em **Commit changes**

O site atualiza automaticamente em ~1 minuto.

---

## Dúvidas frequentes

**A página abriu mas não está gerando POP?**
A ferramenta usa a Claude API. Sem uma chave configurada, ela usa dados de demonstração. Para geração real, a chave precisa ser integrada via backend seguro.

**Posso deixar o repositório privado?**
Sim, mas o GitHub Pages gratuito exige repositório público. Para repositório privado com Pages, é necessário o plano GitHub Pro (pago).

**Como remover do ar?**
Settings → Pages → clique em **None** em Branch → Save.
