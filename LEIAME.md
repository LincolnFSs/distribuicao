# Distribuição de obras: versão para o GitHub Pages

Aplicação para acompanhar a distribuição de obras audiovisuais em mostras e festivais. Ela tem:

- uma lista de festivais com inscrição, prazo e valor;
- uma grade com o status de cada obra em cada festival;
- uma página para cada obra;
- uma página do cliente, que é só de leitura.

A página fica no **GitHub Pages**, que é gratuito e serve só arquivos. Os dados ficam no **Supabase**, que também é gratuito e funciona como banco de dados com login.

## O que tem nesta pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | A aplicação inteira |
| `config.js` | Onde você cola o endereço e a chave do seu Supabase |
| `supabase/1-estrutura.sql` | Cria as tabelas, as regras de segurança e o relatório do cliente |
| `supabase/2-dados-iniciais.sql` | Os festivais, as obras e os status que já estavam cadastrados |

---

## Passo 1: criar o banco no Supabase

1. Crie uma conta em https://supabase.com e clique em **New project**. Escolha um nome, uma senha para o banco (guarde-a) e a região **South America (São Paulo)**.
2. Quando o projeto estiver pronto, abra **SQL Editor** no menu à esquerda e clique em **New query**.
3. Abra o arquivo `supabase/1-estrutura.sql`, copie todo o conteúdo, cole no editor e clique em **Run**. Deve aparecer "Success".
4. Faça o mesmo com `supabase/2-dados-iniciais.sql`.

## Passo 2: criar os acessos da equipe

Só quem tem login consegue ver e editar os dados.

1. Vá em **Authentication → Sign In / Providers → Email** e **desligue "Allow new users to sign up"**. Assim ninguém consegue criar uma conta sozinho.
2. Vá em **Authentication → Users → Add user → Create new user**. Informe o e-mail e a senha de cada pessoa da equipe e marque **Auto Confirm User**.

Para trocar a senha de alguém, use o mesmo menu **Users**.

## Passo 3: ligar a aplicação ao banco

1. No Supabase, vá em **Project Settings → API** (ou **Data API**).
2. Copie a **Project URL** e a chave **anon public**.
3. Abra `config.js` e substitua `https://SEU-PROJETO.supabase.co` e `COLE-AQUI-A-CHAVE-ANON-PUBLIC` pelos seus valores.

> A chave **anon** pode ficar pública: quem protege os dados são as regras criadas no passo 1. **Nunca** coloque a chave **service_role** no `config.js`.

## Passo 4: publicar no GitHub Pages

1. Crie uma conta em https://github.com e clique em **New repository**. Escolha um nome, por exemplo `distribuicao`.
2. No repositório, clique em **Add file → Upload files** e arraste `index.html`, `config.js` e `LEIAME.md`. A pasta `supabase` é opcional: serve só como registro. Clique em **Commit changes**.
3. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
4. Em um ou dois minutos o endereço aparece no topo dessa página, algo como `https://seu-usuario.github.io/distribuicao/`.

> Se o repositório for público, qualquer pessoa consegue ver o código, mas não os dados: sem login, o banco não entrega nada. A página do cliente mostra só a obra do link.

## Usando no dia a dia

- **Equipe:** abra o endereço do GitHub Pages e entre com e-mail e senha.
- **Cliente:** na página da obra, clique em **Compartilhar com o cliente**. Há duas opções:
  - **Link que se atualiza sozinho:** o cliente abre sem login e vê só o relatório daquela obra, sem valores nem observações internas. Se precisar cortar o acesso, use **Gerar link novo**: o link anterior para de funcionar.
  - **Página independente:** baixa um arquivo `.html` com o relatório do dia, para mandar por e-mail ou WhatsApp. Esse arquivo não se atualiza.
- A tela se atualiza sozinha a cada minuto e sempre que você volta para a aba, para mostrar o que outras pessoas mudaram.

## Backup

No Supabase, em **Table Editor**, abra cada tabela (`festivais`, `obras`, `status`) e use **Export → CSV**. No plano gratuito, projetos sem uso por uma semana são pausados. Para reativar, basta clicar em **Restore** no painel.
