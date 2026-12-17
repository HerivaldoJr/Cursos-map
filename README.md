# 🗺️ Mapa Estratificado — Qualificação e Renda (Edição Pública GitHub Pages v2.2)

Versão pública e aberta (**sem senha**, **sem backend** e com **dados demonstrativos mockados**) pronta para publicação direta no **GitHub Pages**, já atualizada com os **filtros rápidos por situação**, **184 nomes dos municípios visíveis**, **14 Regiões de Planejamento IPECE (`01` a `14`)** e **expansão dinâmica de Fortaleza (121 bairros)** — além do importador local de arquivos `.json` caso deseje visualizar sua base real somente na memória do seu navegador.

---

## 🚀 Como Subir para o GitHub Pages (3 Passos)
1. Crie um repositório no GitHub (ex.: `mapa-qualificacao-renda-imh`).
2. Envie **apenas o conteúdo desta pasta `Mapa_IMH_GitHub_Publico/`**:
   - `.nojekyll`
   - `index.html`
   - `dados_demo.js` e `dados_demo.json`
   - `data/geojson/` (`ceara-municipios.geojson`, `fortaleza-bairros.geojson`, `geojson_bundle_imh.js`)
   - `README.md`
3. No GitHub, abra **Settings → Pages → Build and deployment → Source: `Deploy from a branch` (`main` / `/ (root)`)** e clique em **Save**.

---

## 🔒 Privacidade Garantida & Importação de JSON Real Local
- **Zero dados pessoais no código:** `dados_demo.js` e `dados_demo.json` contêm exclusivamente turmas fictícias (`DEMO.2026/...`), unidades modelo e contatos genéricos.
- **Zero senhas ou tokens expostos:** nenhuma credencial ou chave de banco existe nesta pasta.
- **Quer ver seus dados reais dentro do site publicado no GitHub sem subi-los para lá?**
  1. Clique em **`📥 Importar JSON`** no canto superior direito da tela;
  2. Selecione localmente o arquivo `../dados_trabalho/mapa_imh_qr_2026.json` do seu computador;
  3. Os dados reais ficam **somente na memória da sua aba do navegador** (nunca são enviados à internet) e você pode voltar ao modo demonstração clicando em **`🔄 Voltar Demo`**.
