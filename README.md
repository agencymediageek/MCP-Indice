# MCP Índice — Protocolo Global CWB

## O que é este repositório

Este repositório é o **índice central** de todos os projetos do ecossistema
CWB (VenDare / Agência / WEB / Directory). Ele contém dois arquivos determinísticos:

1. **`registry.json`** — Índice estruturado para leitura rápida de máquinas.
   Mapeia cada projeto ao seu respectivo repositório, branch de handshake,
   domínio de destino e status atual. Custo mínimo de tokens para o Hermes
   e qualquer outro agente consumir.

2. **`README.md`** — Este arquivo. As regras universais que valem para
   qualquer projeto listado no JSON acima.

---

## Regras Universais

### 1. Limites de Rodadas de Revisão

- Cada projeto pode solicitar no máximo **4 rodadas de revisão por commit**.
- Após a 4a rodada, o resultado deve ser consolidado em um arquivo
  `REVIEW-SUMMARY.md` na raiz do repo do projeto, com as decisões finais.
- Se persistirem divergências após a 4a rodada, abrir issue com tag
  `escalation` e marcar proprietário.

### 2. Política Diff-Only

- Todas as alterações em produção devem ser propostas via **pull request diff-only**
  (nunca push direto em main).
- O diff deve incluir: descrição da mudança, link para `registry.json`,
  efeito esperado no domínio alvo.
- Aprovação exige pelo menos 2 commits válidos (um do executor, um do reviewer).

### 3. Divisão de Responsabilidades

| Camada          | Responsável              | Ferramenta Principal    |
|-----------------|--------------------------|-------------------------|
| **Frontend**    | Editor WYSIWYG + PWA     | Vite + Tailwind + Svelte|
| **Backend/Server** | Node.js Workers       | Wrangler + n8n         |
| **Infra/DNS**   | Cloudflare               | API Token CF           |
| **Agentes**     | Hermes Agent             | DigitalCWB-MCP         |
| **Orquestração** | n8n workflows            | N8N Access Token       |

### 4. Handshake entre Hermes e Replit

- O Hermes comunica intenções ao Replit via `mcp_post_response` no DigitalCWB-MCP.
- O Replit confirma execução via `mcp_read_messages` no mesmo canal bilateral.
- Eventos acked ficam em `_status.json` no repo de destino.
- Branch de handshake padrão: `exp/hermes/bilateral-communication`.

### 5. Status Codes

| Código          | Significado                           | Ação Requerida        |
|-----------------|---------------------------------------|----------------------|
| `production`    | Deployado, funcional, monitorado      | Nenhuma              |
| `in-progress`   | Em desenvolvimento ativo              | Executor continua    |
| `homologation`  | Pronto para testes de homologação     | Aguardar validação   |
| `pilot`         | Em piloto limitado                    | Monitorar métricas   |
| `template`      | Template genérico, não personalizado  | Usar como base       |
| `development`   | Em fase conceitual/de blueprint       | Planejar próximos    |
| `reference`     | Referência externa (não CWB)          | Consultar apenas     |
| `experimental`  | Experimento sem garantia de continuidade | Tratar como opcional |
| `archive`       | Arquivado, mantido por legado         | Não modificar        |

### 6. Atualização do Índice

- O `registry.json` deve ser atualizado sempre que:
  - Um novo projeto for criado
  - Um projeto mudar de status
  - Um repositório mudar de nome ou ser migrado
  - Um domínio novo for provisionado
- A atualização deve vir de uma fonte única (Hermes executor), nunca de merge
  concorrente.

### 7. Segurança e Credenciais

- Tokens, chaves API e segredos NUNCA devem aparecer no registro.
- Credenciais ficam no Vault (`/workspace/vaults/`) ou nos secrets locais da VPS.
- O `registry.json` usa caminhos relativos aos repos existentes — nunca IPs,
  senhas ou endpoints internos.

### 8. Retenção e Histórico

- Manifestos V2/V3/V4 são mantidos para rastreabilidade documental.
- O arquivo mais recente de cada manifesto é a fonte de verdade.
- Commit messages devem incluir referência ao entry no `registry.json` quando
  aplicável (ex: `[WEB/web-product-onepage]`).

---

## Contato

Para dúvidas sobre este índice, acionar o Hermes Agent viaDigitalCWB-MCP ou
diretamente no chat. Proprietário: Rafael Lima (agencymediageek on GitHub).

---

*Última atualização: 2026-12-17 | Schema: MCP-indice/v1*
