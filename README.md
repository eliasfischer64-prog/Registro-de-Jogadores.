# Chat Anônimo — projeto configurado

Projeto Supabase criado e conectado ao `index.html`.

## Recursos do MVP
- Entrada por sessão anônima, sem e-mail ou senha.
- Apelido de 2 a 20 caracteres.
- Criar conversa privada individual e compartilhar código de convite.
- Entrar com código de convite; máximo de duas pessoas por sala.
- Mensagens em tempo real e histórico no banco.
- Denunciar e bloquear usuários.
- Mensagens limitadas a 1.000 caracteres.
- Políticas RLS habilitadas nas tabelas.

## Passo obrigatório antes de testar
No painel Supabase do projeto **Chat Anônimo**:
1. Abra Authentication → Sign In / Providers (ou Authentication → Providers).
2. Ative **Allow anonymous sign-ins / Anonymous Sign-Ins**.
3. Salve a configuração.

O cliente já está configurado com a Project URL e a chave publicável deste projeto. A chave publicável pode ficar no navegador; nunca substitua por `service_role` ou por uma Secret key.

## Publicar na Vercel
1. Baixe e extraia o ZIP.
2. Entre na Vercel e crie um projeto novo (ou use um projeto separado para este chat).
3. Envie a pasta `chat-anonimo` ou conecte um repositório com estes arquivos.
4. Para um site estático simples, deixe Build Command vazio e Output Directory como `.` se a Vercel solicitar.
5. Abra o endereço publicado e teste criando uma sala e entrando com o código em outro navegador/dispositivo.

## Limitações e segurança
- Sessões anônimas não usam e-mail, mas não são recuperáveis se a pessoa limpar os dados do navegador ou trocar de dispositivo. Portanto, não prometa anonimato absoluto.
- As mensagens ficam armazenadas no banco; não há criptografia ponta a ponta.
- Denúncias são gravadas, mas ainda não existe painel administrativo para analisá-las. Não anuncie que denúncias são monitoradas.
- Antes de divulgar amplamente, acrescente CAPTCHA/limites antiabuso e um fluxo de moderação. Compartilhe o código de convite somente com a pessoa pretendida.
- Não compartilhe nome completo, telefone, endereço, escola, localização, fotos ou outros dados pessoais.

## Estrutura
- `index.html`: interface web.
- `supabase/schema.sql`: tabelas, funções, políticas RLS e publicação Realtime.
