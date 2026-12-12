# Registro de Jogadores

Aplicação pública para inscrição e consulta de aprovação de jogadores da pelada.

## Acesso público
- URL pública: https://registro-de-jogadores.vercel.app/
- Qualquer pessoa com o link pode abrir o formulário, sem conta ou convite.
- A aplicação é estática: o arquivo principal é `index.html`.
- O cadastro é enviado à função Supabase `player-registration`.
- A lista pública mostra somente jogadores aprovados.
- A área administrativa exige nome autorizado, código e sessão temporária.

## Hospedagem na Vercel
O projeto não precisa de etapa de build nem de diretório de saída separado:
- Framework Preset: Other
- Build Command: deixar vazio
- Output Directory: deixar vazio ou usar `.`
- Root Directory: `./`

Conecte este repositório à Vercel e mantenha a branch de produção como `main`. Cada commit na branch conectada poderá iniciar uma nova implantação automaticamente. O commit no GitHub, sozinho, não comprova que a Vercel concluiu a implantação; confira o estado em Deployments.

## Banco de dados Supabase
- Projeto: `aqbftbwigcinybssvemn`
- URL: `https://aqbftbwigcinybssvemn.supabase.co`
- Tabela de jogadores: `public.players`
- Função Edge: `player-registration`

A chave publicável usada no navegador é própria para aplicações públicas. Nunca coloque `service_role`, chave secreta ou senha do banco no HTML, no GitHub ou em variáveis públicas da Vercel. A função Edge usa os segredos do lado do servidor.

## Regras de acesso
- Visitantes podem enviar inscrições pela função Edge.
- Visitantes podem consultar apenas os registros aprovados na lista pública.
- A leitura pública da tabela `players` é limitada por RLS ao status `approved`.
- Inserção e decisões administrativas não são liberadas diretamente para o navegador.
- Aprovar/reprovar e visualizar todos os cadastros exige sessão administrativa validada pela função Edge.

## Teste após publicar
1. Abra a URL pública em dois dispositivos ou navegadores.
2. Envie um cadastro de teste em um deles.
3. Entre na área ADM para analisar o cadastro.
4. Após aprovar, confirme que ele aparece na lista pública do outro dispositivo.
5. Confirme também que um visitante sem sessão ADM não consegue abrir o painel administrativo.

## Observação
O banco Supabase já possui a tabela `players`, RLS habilitado e a função `player-registration` ativa. A Vercel hospeda a interface; o Supabase armazena e processa os dados. São serviços separados e ambos precisam estar disponíveis.
