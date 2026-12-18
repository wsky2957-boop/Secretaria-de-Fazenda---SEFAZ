# Portal SEFAZ-SP — Nacional Player

Protótipo visual e interativo para o portal institucional da Secretaria da Fazenda do Estado de São Paulo no ambiente Nacional Player.

## Arquivos
- `index.html` — estrutura do portal e tela de acesso.
- `style.css` — identidade visual responsiva.
- `app.js` — navegação, módulos, cadastros, solicitações e simulação de cargos.
- `logo-estado.png` — versão redesenhada do símbolo enviado, sem o ícone de microfone.

## Publicação gratuita no GitHub Pages
1. Crie um repositório público chamado `sefaz-sp-nacional-player`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione `main` e `/ (root)`, depois clique em **Save**.
6. O endereço será `https://SEU-USUARIO.github.io/sefaz-sp-nacional-player/`.

## Demonstração
Na tela inicial, use **Entrar como administrador (demonstração)** para abrir a área administrativa. Também é possível criar usuários de teste e solicitar cargos.

## Limites importantes
Esta versão é um protótipo estático: os dados ficam no `localStorage` do navegador, não são compartilhados entre visitantes e podem ser apagados pelo usuário. O login, CPF, senha, cargos e permissões não são seguros para produção. Não use CPF ou senhas reais. Antes de disponibilizar ao público, implemente autenticação e banco de dados no servidor (por exemplo, Supabase/Firebase), regras de autorização no backend, proteção de dados pessoais, logs e backups. O botão de administrador de demonstração é aberto e não pode ser usado como controle real de acesso.

O módulo **Consultoria da SEFAZ-SP** aparece fechado. O cadastro de empresas começa vazio, sem informações pré-preenchidas. A estrutura da SEFAZ exibe a hierarquia solicitada, sem nomes inventados.
