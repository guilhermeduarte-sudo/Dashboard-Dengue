# Dashboard Epidemiológico da Dengue - Porto Nacional/TO

Site criado em HTML, CSS e JavaScript para apresentar dados de dengue por ano e por bairro.

## Arquivos principais

- `index.html`: página inicial.
- `dashboard.html`: painel com indicadores e gráficos.
- `sobre.html`: página explicativa.
- `css/style.css`: estilo geral.
- `css/dashboard.css`: estilo do dashboard.
- `js/dashboard.js`: leitura da planilha, filtros e gráficos.
- `dados/Base_Dengue_Organizada.xlsx`: base de dados.

## Como executar

1. Abra a pasta no Visual Studio Code.
2. Instale a extensão ****.
3. Clique com o botão direito em `index.html`.
4. Selecione **Open with **.

Importante: não abra o arquivo direto com duplo clique, porque o navegador pode bloquear a leitura da planilha Excel. Use o .

## Estrutura esperada da planilha

A planilha precisa ter colunas equivalentes a:

- Bairro
- Ano
- Casos

O script aceita variações simples como `Total`, `Quantidade`, `Número de casos`.

## Funcionalidades

- Total de casos.
- Total de bairros.
- Ano com mais casos.
- Média anual.
- Casos por ano.
- Casos por bairro.
- Evolução temporal.
- Distribuição por ano.
- Tema claro/escuro.
- Pesquisa de bairros.
- Exportação dos gráficos em PNG.
- Impressão ou salvamento em PDF pelo navegador.

## Observação sobre login

Login real exige backend, banco de dados e autenticação. Esta versão é estática e pronta para publicação gratuita no GitHub Pages, Netlify ou Vercel.
