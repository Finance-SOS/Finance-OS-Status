<div align="center">
  <h1>Finance OS — Status &amp; Monitoramento</h1>
  <p><strong>Página pública de disponibilidade e tempo de resposta do ecossistema <a href="https://www.osfinance.com.br/">Finance OS</a>, atualizada automaticamente via GitHub Actions (<a href="https://upptime.js.org">Upptime</a>).</strong></p>

  <p>
    <a href="https://finance-sos.github.io/Finance-OS-Status/">
      <img src="https://img.shields.io/badge/Status_Page-Ao_Vivo-059669?style=for-the-badge&logo=statuspage&logoColor=white&labelColor=0D262E" alt="Abrir Status Page" />
    </a>
    &nbsp;
    <a href="https://www.osfinance.com.br/">
      <img src="https://img.shields.io/badge/Acessar_App-osfinance.com.br-156773?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=0D262E" alt="Acessar Finance OS" />
    </a>
  </p>
</div>

---

## 📡 Status ao Vivo

<!--live status-->
Os indicadores ao vivo são preenchidos automaticamente após a primeira execução do workflow `Uptime CI`.

## 📊 Serviços Monitorados

<!--start: status pages-->
| Serviço | URL |
| :--- | :--- |
| Finance OS (App Web) | `https://www.osfinance.com.br/` |
| Finance OS (Privacidade & LGPD) | `https://www.osfinance.com.br/privacidade` |
| Finance OS (Digital Asset Links Android) | `https://www.osfinance.com.br/.well-known/assetlinks.json` |
| Finance OS (Landing Page) | `https://finance-sos.github.io/Finance-OS-LP/` |
| Finance OS (Documentação) | `https://finance-sos.github.io/Finance-OS-Docs/` |
<!--end: status pages-->

---

## ⚙️ Como ativar no GitHub (Setup único)

1. Crie o repositório público `Finance-SOS/Finance-OS-Status` e faça push deste conteúdo para `main`.
2. Em **Settings → Actions → General → Workflow permissions**, selecione **Read and write permissions**.
3. Crie um Personal Access Token (`repo` + `workflow`) e salve como secret `GH_PAT` em **Settings → Secrets and variables → Actions** (necessário para o Upptime commitar histórico e publicar na branch `gh-pages`).
4. Em **Settings → Pages**, configure **Source: Deploy from a branch → `gh-pages` / `/ (root)`**.
5. Em **Actions**, dispare manualmente `Uptime CI` e `Static Site CI` uma vez para gerar a primeira versão imediatamente.
