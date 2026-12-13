# 🎱 Sistema de Geração de Cartelas e Gestão de Vendas de Bingo (PWA)

Sistema completo para geração de cartelas de bingo (padrão **75 bolas com centro livre**), exportação direta em **PDF A4 com quebra de página real e QR Code** (**4, 5 ou 6 cartelas iguais por folha**, referentes aos prêmios), backup histórico de impressão na planilha e aplicativo web progressivo (**PWA**) para controle de vendas em campo, leitura de QR Code pela câmera, baixa de pagamentos, atribuição de faixas e conferência de autenticidade.

---

## 🏗️ Arquitetura do Projeto

O projeto utiliza uma arquitetura *serverless* de baixo custo e fácil manutenção:

- **Banco de Dados & Diagramação:** Google Sheets (`Config`, `Cartelas_Base`, `Vendas`, `Vendedores`, `Impressao` e `Backup_Impressao`).
- **Backend / API REST & Gerador de PDF:** Google Apps Script (`Codigo.gs`) implantado como Web App, com conversão nativa HTML → PDF (`MimeType.PDF`) e validação de permissões no servidor.
- **Frontend Mobile (PWA):** HTML5, CSS3 e JavaScript puro (`index.html`, `manifest.json`, `sw.js`) hospedado no **GitHub Pages**, instalável na tela inicial do celular, com leitor de QR Code via câmera (`html5-qrcode`).

---

## 📁 Estrutura de Arquivos

```text
├── Codigo.gs        # Script do Google Apps Script (setup, planilha, PDF A4 com QR Code e API)
├── index.html       # Interface do PWA (Login, Vendas + QR, Vendidos, Conferência + QR e Admin)
├── manifest.json    # Manifesto PWA para instalação no Android/iOS
├── sw.js            # Service Worker para cache offline de assets estáticos
└── README.md        # Documentação de implantação e operação
