# Gerador de Orçamentos

Aplicativo web de arquivo único (`index.html`) para criar orçamentos e salvar em PDF.

## Recursos
- Cabeçalho com logo e dados da empresa (CNPJ, endereço, telefone, e-mail)
- Cadastro de clientes dentro do app e importação de planilha de clientes (.xlsx ou .csv), com busca
- Cadastro de produtos e serviços dentro do app e importação de planilha (.xlsx ou .csv), com busca
- Desconto, forma de pagamento, prazo de término da obra e observações
- Opção de não mostrar o valor de cada item, só o total
- Geração de PDF (A4), botão para compartilhar o PDF anexado (no Android)
- Salvar e carregar os dados (empresa, logo, clientes e itens) em um arquivo `dados-orcamentos.json`

## Planilhas
- **Itens:** 1ª coluna descrição, 2ª coluna preço.
- **Clientes:** linha de títulos com nome, CNPJ/CPF, telefone e e-mail (sem títulos, use essa ordem de colunas).

## Como rodar
Abra o `index.html` no navegador ou publique com o GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / root.

## Dependências (CDN, versões fixas)
- SheetJS 0.18.5 (leitura de planilhas)
- html2canvas 1.4.1 e jsPDF 2.5.1 (geração do PDF)

Os dados da empresa e a logo também ficam no `localStorage` do navegador.

## Login com Google e Drive
Ao abrir, a ferramenta mostra o cartão **Conta Google (Drive)**. Depois do login, ela cria a pasta **Orçamentos** no Drive da pessoa e guarda ali:
- `dados-orcamentos.json`: dados da empresa, logo, clientes, produtos e serviços (salvo sozinho a cada mudança);
- o PDF de cada orçamento gerado (ou compartilhado).

Cada pessoa usa o próprio Drive. A permissão pedida é `drive.file`: o app só enxerga os arquivos que ele mesmo criou. Ao entrar, se já houver dados na pasta, eles substituem os do aparelho; se não houver, os do aparelho são enviados.

### Configuração (uma vez, por quem publica o app)
1. Em https://console.cloud.google.com, crie um projeto.
2. **APIs e serviços → Biblioteca**: ative a **Google Drive API**.
3. **Tela de permissão OAuth**: tipo *Externo*; informe nome do app e e-mail; em *Escopos* adicione `.../auth/drive.file` e `.../auth/userinfo.email`. Enquanto o app estiver em *Teste*, só as contas cadastradas como *Usuários de teste* conseguem entrar; para liberar a outras pessoas, publique o app.
4. **Credenciais → Criar credenciais → ID do cliente OAuth → Aplicativo da Web**. Em *Origens JavaScript autorizadas* coloque só o endereço do site, sem caminho (ex.: `https://SEU-USUARIO.github.io`).
5. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`) e cole no campo do app ou na constante `GOOGLE_CLIENT_ID` do `index.html`.

Observações: o login exige internet e o site em HTTPS. Sem conexão, o app continua funcionando com os dados do aparelho, mas os PDFs gerados nesse período não são enviados ao Drive.

## Importar do Google Planilhas
Com o login feito, os botões **Importar do Google Planilhas** (em *Cliente e orçamento* e em *Itens*) abrem o seletor do Google para a pessoa escolher a planilha. Os dados entram no cadastro e são salvos sozinhos no `dados-orcamentos.json` da pasta **Orçamentos** do Drive. Planilhas do Google, .xlsx e .csv do Drive funcionam. Só a **primeira aba** é lida, com o mesmo formato da importação por arquivo:
- **Itens:** coluna A descrição, coluna B preço.
- **Clientes:** linha de títulos com nome, CNPJ/CPF, telefone e e-mail (sem títulos, use essa ordem).

Configuração extra no Google Cloud (além do passo a passo acima):
1. **APIs e serviços → Biblioteca**: ative a **Google Picker API**.
2. **Credenciais → Criar credenciais → Chave de API**. Restrinja a chave ao seu site (referenciadores HTTP) e à Google Picker API.
3. Copie o **Número do projeto** (aparece no painel inicial do projeto).
4. No cartão *Conta Google* do app, informe o **Client ID**, a **Chave de API** e o **Número do projeto** (ou coloque nas constantes `GOOGLE_CLIENT_ID`, `GOOGLE_API_KEY` e `GOOGLE_APP_ID` do `index.html`).

A permissão continua sendo `drive.file`: o app só acessa as planilhas que a pessoa escolher no seletor.
