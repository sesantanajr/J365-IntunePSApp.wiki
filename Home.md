# J365 IntunePSApp — Official Wiki (EN / PT-BR)

Welcome to the official **J365 IntunePSApp 3.0.10** documentation wiki! / Bem-vindo à Wiki oficial do **J365 IntunePSApp 3.0.10**!

**J365 IntunePSApp** packages any Windows `.msi` or `.exe` installer — or any application from the 16,700+ winget catalog and the Microsoft Store — into a standardized, production-ready **Microsoft Intune** Win32 package built on **PSAppDeployToolkit v4**, with zero scripting required.

---

## Choose Your Language / Escolha o Idioma

<table>
<tr>
<td width="50%" valign="top">

### English Documentation

1. **[Getting Started](Getting-Started)** — Requirements, portable vs installed mode, first-run setup & updates
2. **[Catalog & Installer Analysis](Catalog-and-Installer-Analysis)** — 16.7k+ winget database, 338 curated apps, MSI table walk & EXE stub detection
3. **[8-Step Packaging Workflow](Packaging-Workflow)** — Step-by-step guide through the visual editor & revision tracking
4. **[Install & Uninstall Core Engine](Install-and-Uninstall-Engine)** — Silent vs Notify modes, `.mst` transforms, version cleanup, Electron `/allusers`, `1618`/`69001`/`69002`
5. **[Detection Rules & Package Mark](Detection-Rules-and-Package-Mark)** — Registry, ProductCode, File, Composite `RegistryAndFile`, version comparison & `ReinstallRound`
6. **[Ready-Made Actions (23)](Ready-Made-Actions)** — Files, all-users `HKCU`, services, firewall, certificates, fonts & script auditing
7. **[Batch Packaging & Kits](Batch-Packaging-and-Kits)** — Multi-app builds, N+1 prefetching, `.j365batch.json` kits & CSV reports
8. **[Publishing to Intune & Supersedence](Publishing-to-Intune-and-Supersedence)** — PKCE & TPM certificate auth, Graph uploads, assignments, supersedence & Status in Intune
9. **[Script Signing & App Control](Script-Signing-and-App-Control)** — Authenticode SHA-256 signing, `.cer` export, OMA-URI Trusted Publishers & WDAC
10. **[CLI & CI/CD Automation](CLI-and-Automation)** — `--analyze`, `--build`, `--batch`, `--audit`, `--catalog-search` & pipeline examples
11. **[Architecture & Security Model](Architecture-and-Security)** — Engine internals, PowerShell AST validation, supply-chain & zero-secret auth
12. **[Troubleshooting & Error Codes](Troubleshooting-and-Error-Codes)** — Complete Intune, MSI & PSADT v4 error code dictionary and logs
13. **[FAQ](FAQ)** — Common questions & answers for Intune administrators

</td>
<td width="50%" valign="top">

### Documentação em Português (Brasil)

1. **[Início Rápido](Inicio-Rapido)** — Requisitos, modo portátil vs instalado, preparação inicial e atualizações
2. **[Catálogo e Análise de Instaladores](Catalogo-e-Analise-de-Instaladores)** — Banco de 16,7 mil apps, 338 apps curados, leitura de tabelas MSI e detecção EXE
3. **[Fluxo de Empacotamento em 8 Etapas](Fluxo-de-Empacotamento)** — Guia completo pelas telas do editor e controle de revisão
4. **[Motor de Instalação e Desinstalação](Motor-de-Instalacao-e-Desinstalacao)** — Modos Silencioso vs Notificação, `.mst`, limpeza de versões, Electron `/allusers`, `1618`/`69001`/`69002`
5. **[Regras de Detecção e Marca do Pacote](Regras-de-Deteccao-e-Marca-do-Pacote)** — Registro, Código do Produto, Arquivo, Composta `RegistryAndFile`, versões e `ReinstallRound`
6. **[Ações Prontas (23)](Acoes-Prontas)** — Arquivos, `HKCU` para todos os usuários, serviços, firewall, certificados, fontes e auditoria
7. **[Empacotamento em Lote e Kits](Empacotamento-em-Lote-e-Kits)** — Geração múltipla, pré-download N+1, kits `.j365batch.json` e relatórios CSV
8. **[Publicação no Intune e Substituição](Publicacao-no-Intune-e-Substituicao)** — Conexão PKCE e certificado TPM, Graph, atribuições, supersedence e Status no Intune
9. **[Assinatura de Scripts e App Control](Assinatura-de-Scripts-e-App-Control)** — Assinatura Authenticode SHA-256, exportação `.cer`, OMA-URI Editores Confiáveis e WDAC
10. **[Linha de Comando e Automação](Linha-de-Comando-e-Automacao)** — `--analyze`, `--build`, `--batch`, `--audit`, `--catalog-search` e exemplos de CI/CD
11. **[Arquitetura e Segurança](Arquitetura-e-Seguranca)** — Estrutura interna do motor, validação AST PowerShell, cadeia de suprimentos e zero segredos
12. **[Solução de Problemas e Códigos de Erro](Solucao-de-Problemas-e-Codigos-de-Erro)** — Dicionário completo de erros do Intune, MSI e PSADT v4 e localização de logs
13. **[Perguntas Frequentes (FAQ)](Perguntas-Frequentes)** — Respostas rápidas às dúvidas mais comuns de administradores Intune

</td>
</tr>
</table>

---

## End-to-End Architecture / Arquitetura de Ponta a Ponta

```mermaid
flowchart LR
    A["Installer (.msi / .exe)<br/>or Winget / Store Catalog"] --> B["InstallerAnalyzer & MsiReader<br/>+ 338 Curated Apps"]
    B --> C["8-Step Editor / CLI<br/>Actions · Branding · Validation"]
    C --> D["ScriptGenerator<br/>PSADT v4 + Pure-ASCII Detection"]
    D --> E["Optional Authenticode Signing<br/>+ .intunewin Packager"]
    E --> F["Windows Sandbox Test<br/>& Microsoft Graph Publish"]
    F --> G["Status in Intune<br/>& Supersedence Rollout"]
```

---

## Quick Links / Links Rápidos

- **Download v3.0.10 (Windows x64 Portable):** [J365-IntunePSApp-3.0.10-win-x64.zip](https://github.com/sesantanajr/J365-IntunePSApp/releases/download/v3.0.10/J365-IntunePSApp-3.0.10-win-x64.zip)
- **Release Notes:** [v3.0.10 on GitHub](https://github.com/sesantanajr/J365-IntunePSApp/releases/tag/v3.0.10)
- **User Manual (Illustrated):** [English](https://github.com/sesantanajr/J365-IntunePSApp/blob/main/docs/USER-GUIDE.md) · [Português](https://github.com/sesantanajr/J365-IntunePSApp/blob/main/docs/USER-GUIDE.pt-BR.md)
- **Repository:** [sesantanajr/J365-IntunePSApp](https://github.com/sesantanajr/J365-IntunePSApp)
- **Author:** [Sérgio Sant'Ana Junior](https://www.linkedin.com/in/sergiosantanacloud/) · [Jornada 365](https://jornada365.cloud)
