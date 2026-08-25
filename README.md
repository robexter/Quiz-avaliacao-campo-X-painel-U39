# Quiz - Avaliação Campo e Painel U39

PWA estático pronto para GitHub Pages. Inclui 48 questões do material: todas as questões objetivas com resposta marcada e as questões discursivas. Enunciados e alternativas são apresentados como quiz interativo, mantendo o texto do PDF e sem mostrar as folhas escaneadas. As questões sem resposta marcada foram excluídas.

## Configuração obrigatória do Supabase

1. No Supabase, abra **SQL Editor > New query**.
2. Cole todo o conteúdo do arquivo `supabase-setup.sql` e clique em **Run**.
3. Abra **Authentication > Providers > Email** e desative **Confirm email**.
4. Abra **Authentication > Users > Add user**.
5. Crie o usuário `admin@quiz-u39.app`, defina uma senha administrativa segura e marque a opção para confirmar automaticamente o usuário.
6. Volte ao SQL Editor e execute: `update public.profiles set role='admin',status='approved' where login='admin';`

Sem esses passos, o cadastro compartilhado e o painel do administrador não funcionarão.

## Acesso com digital

- O primeiro acesso do membro é obrigatório com login e senha, após a aprovação do administrador.
- Depois do primeiro acesso, o usuário pode ativar a digital no aparelho.
- Nos acessos seguintes, pode escolher entre login e senha ou digital.
- A biometria utiliza WebAuthn e depende de navegador compatível, HTTPS e bloqueio de tela/digital configurado no aparelho.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Extraia o ZIP e envie **o conteúdo extraído**, incluindo as pastas `icons` e `question-assets`, para a raiz do repositório. Não envie apenas o ZIP.
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main`, pasta `/root`, e clique em **Save**.
6. Aguarde a publicação e abra o endereço informado pelo GitHub.

## Instalar no celular

- Android/Chrome: abra o site e toque no botão laranja **Instalar app**.
- iPhone/Safari: toque em **Compartilhar > Adicionar à Tela de Início**. O iPhone não exibe o evento automático de instalação.

## Administrador

- Login: `admin`
- Senha: definida e administrada exclusivamente no Supabase.

Depois de entrar no painel, o administrador pode usar a seção **Alterar minha senha**. É necessário informar a senha atual, a nova senha e a confirmação. A alteração é enviada diretamente ao Supabase.

## Dados compartilhados

Cadastros, aprovações, bloqueios, sessões, resultados e ranking ficam centralizados no Supabase e podem ser acessados em aparelhos diferentes. A digital continua vinculada ao aparelho em que foi cadastrada.

Os logins informados pelos membros são convertidos internamente em identificadores de autenticação válidos. Espaços, acentos e símbolos no login não provocam erro de formato de e-mail.
