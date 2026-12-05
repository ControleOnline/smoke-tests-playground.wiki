# smoke-tests-playground

<p align="center">
  <img src="https://www.controleonline.com/wp-content/uploads/2018/09/logo_cc_sembranco.svg" alt="Controle Online" width="320" />
</p>

<p align="center">
  <a href="https://www.controleonline.com/">
    <img src="https://img.shields.io/badge/Site%20institucional-controleonline.com.br-0B6B3A?style=for-the-badge" alt="Site institucional" />
  </a>
  <a href="https://github.com/sponsors/controleonline">
    <img src="https://img.shields.io/badge/Doa%C3%A7%C3%A3o-GitHub%20Sponsors-FF5E3A?style=for-the-badge" alt="Doação" />
  </a>
  <a href="https://github.com/ControleOnline/api-community/wiki">
    <img src="https://img.shields.io/badge/Api-Home-smoke%20tests%20playground-5C4D7D?style=for-the-badge" alt="Api-Home" />
  </a>
  <a href="https://github.com/ControleOnline/app-community/wiki">
    <img src="https://img.shields.io/badge/App-Home-smoke%20tests%20playground-2F855A?style=for-the-badge" alt="App-Home" />
  </a>
  <a href="https://ajuda.controleonline.com/">
    <img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o%20para%20clientes-ajuda.controleonline.com-2F855A?style=for-the-badge" alt="Documentação para clientes" />
  </a>
</p>

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Objetivo

Home base da wiki tecnica do submodulo `smoke-tests-playground`.

Bundle Symfony que expõe smoke tests (Playwright e correlatos) como **API JSON** (`GET /tests`), sem UI HTML. Agrega reports locais e remotos em um índice com status, progresso, tipos, suites, testes, artifacts e metadados de flowchart do admin.

## Acesso rapido

| Destino | Link |
| --- | --- |
| Repositorio | https://github.com/ControleOnline/smoke-tests-playground |
| Wiki principal (API) | https://github.com/ControleOnline/api-community/wiki |
| Wiki complementar (App) | https://github.com/ControleOnline/app-community/wiki |
| Documentação para clientes | https://ajuda.controleonline.com/ |
| read.me | https://read.me/ |
| Linkra | https://linkra.co/ |

## Categorias

### Contratos e índice JSON

| Página | Descrição |
| --- | --- |
| [Playground JSON: flowchartIds e links do admin](Playground-JSON-flowchartIds-e-links-admin) | Contrato `flowchartIds` / `flowchartLinks` / `flowKey`, agrupamento `flowcharts[]` no índice, regra de não inventar vínculo |

### Instalação e operação

| Página | Descrição |
| --- | --- |
| [Instalacao](Instalacao) | Instalação do módulo no contexto `api-community` |

### Referências

| Página | Descrição |
| --- | --- |
| [README](README) | README migrado do repositório (rotas, env, contrato base do índice) |
| [Template de submódulo](Template-Home-Submodulo) | Template institucional de Home |

## Padrão

1. logo institucional
2. botao de doacao e site
3. resumo do proposito do submodulo
4. links para a wiki principal e para a wiki complementar
5. contratos, integracoes e troubleshooting do proprio modulo

## Contexto

Esta pagina deve ser a porta de entrada do modulo. Quando o modulo precisar de detalhe funcional, a documentacao continua nesta wiki e nao no AGENTS.md.

Programa de produto relacionado (smokes E2E do fluxo Venda/produção): [app-community#601](https://github.com/ControleOnline/app-community/issues/601) · [admin flowchart 1](https://admin.controleonline.com/admin/flowcharts/1).
