# Projeto Mapbox - Visualização de ZEIS

Este projeto demonstra a visualização de Zonas Especiais de Interesse Social (ZEIS) em um mapa interativo utilizando Mapbox GL JS.

## Como Colaborar

Para configurar e executar este projeto localmente, siga os passos abaixo:

### 1. Pré-requisitos

*   Um navegador web moderno (Chrome, Firefox, Edge, Safari).
*   Python (para iniciar um servidor web local simples) ou Node.js com `npx serve`.
*   Uma conta Mapbox (para obter um token de acesso e criar um estilo de mapa personalizado).

### 2. Configuração Inicial

1.  **Clone o Repositório:**
    ```bash
    git clone <URL_DO_SEU_REPOSITORIO>
    cd projeto_mapbox
    ```

2.  **Configurar Token de Acesso Mapbox:**
    *   Abra o arquivo `env.js`.
    *   Substitua `""` pelo seu token de acesso público do Mapbox. Seu `env.js` deve ficar assim:
        ```javascript
        // Substitua pelo seu token do Mapbox
        const MAPBOX_TOKEN = "SEU_TOKEN_AQUI";
        ```
    *   **Importante:** O arquivo `env.js` está no `.gitignore` para evitar que seu token seja publicado acidentalmente.

3.  **Configurar Estilo do Mapa Mapbox:**
    *   O projeto utiliza um estilo de mapa personalizado. Você pode criar o seu próprio estilo no Mapbox Studio.
    *   Vá para [Mapbox Studio](https://studio.mapbox.com/).
    *   Crie um novo estilo ou duplique um existente.
    *   Publique seu estilo.
    *   Copie a "URL do Estilo" (ex: `mapbox://styles/seu-usuario/seu-id-do-estilo`).
    *   Abra o arquivo `index.html` e localize a linha `const styleURL = STYLE_URL;`.
    *   Substitua `STYLE_URL` pela URL do seu estilo (ex: `const styleURL = 'mapbox://styles/seu-usuario/seu-id-do-estilo';`).

### 3. Executando o Projeto Localmente

Para evitar erros de CORS (Cross-Origin Resource Sharing), você precisa servir os arquivos do projeto através de um servidor web local.

1.  **Abra o Terminal/Prompt de Comando** na pasta raiz do projeto (`projeto_mapbox`).
2.  **Inicie um servidor web local:**
    *   **Com Python:**
        ```bash
        python -m http.server 8000
        ```
    *   **Com Node.js (se tiver `npx` e `serve` instalados):**
        ```bash
        npx serve .
        ```
3.  **Acesse no Navegador:** Abra seu navegador e navegue para `http://localhost:8000` (ou a porta indicada pelo seu servidor).

### 4. Adicionando e Carregando o GeoJSON das ZEIS (`zeis_recife.geojson`)

O arquivo `zeis_recife.geojson` contém os dados geográficos das ZEIS. Ele é carregado localmente pelo projeto.

**Para carregar o `zeis_recife.geojson` no Mapbox Studio (opcional, mas útil para estilos personalizados):**

Se você quiser que os dados das ZEIS façam parte do seu estilo base no Mapbox Studio (em vez de serem adicionados dinamicamente pelo código), você pode fazer o upload como um tileset:

1.  **Vá para Mapbox Studio** e selecione a seção **"Tilesets"**.
2.  Clique em **"New tileset"**.
3.  Faça o upload do arquivo `zeis_recife.geojson`.
4.  Após o upload e processamento, você terá um tileset que pode ser adicionado como uma camada ao seu estilo de mapa personalizado no Mapbox Studio.
5.  Se você adicionar o `zeis_recife.geojson` como um tileset ao seu estilo, você pode remover a parte do código em `index.html` que adiciona a fonte `zeis-data` e as camadas `zeis-areas`, `zeis-highlighted` e `zeis-labels` programaticamente, e configurá-las diretamente no Mapbox Studio. **No entanto, a abordagem atual (carregar localmente) é perfeitamente funcional e mais flexível para dados que mudam frequentemente.**