# Skill: Radar e Memória

## Propósito

Evitar perda de contexto entre sessões. Mantém uma **memória viva por projeto** e um **catálogo navegável** (radar) que lista cada memória com dia, título, percentual de execução e onde parou (preview).

## Onde fica

No workspace do projeto, sob a pasta `memoria/`:

- `memoria/sessao-atual.md` — memória viva transversal (sessão geral): onde paramos, o que foi feito, pendências, comandos de validação e contexto avaliado como interessante.
- `memoria/000-catalogo.md` — catálogo do radar geral. Lista todas as memórias: `| AAAA-MM-DD | Título curto | % | Preview de onde parou | Última atualização |`.
- `memoria/projetos/<nome-do-projeto>/` — memória persistida de cada projeto:
  - `sessao-atual.md` — memória viva do projeto: onde paramos, o que foi feito, pendências, comandos de validação.
  - `catalogo.md` — catálogo do projeto: `| Memoria (dia) | Título | % | Onde paramos (preview) | Última atualização |`.

## Estrutura por projeto

Cada projeto no ecossistema tem sua própria pasta de memória, independente dos outros. Isso evita que o contexto de um projeto vaze para outro e permite retomar qualquer projeto sozinho.

Projetos mapeados atualmente:

| Projeto | Caminho da memória |
|---------|-------------------|
| infra | `memoria/projetos/infra/` |
| incident-pipeline | `memoria/projetos/incident-pipeline/` |
| site | `memoria/projetos/site/` |
| TheSeed | `memoria/projetos/TheSeed/` |

## Protocolo de alimentação constante (obrigatório)

Antes de encerrar **qualquer sessão** — especialmente quando os tokens estiverem finalizando — o agente deve:

1. Para cada projeto modificado na sessão:
   - Atualizar `memoria/projetos/<projeto>/sessao-atual.md` com:
     - O que foi feito nesta sessão
     - Onde parou (ponto exato de retomada)
     - Pendências restantes (com status)
     - Comandos de validação para retomar
   - Atualizar `memoria/projetos/<projeto>/catalogo.md` adicionando/atualizando a linha com dia, título, percentual de execução, preview e timestamp.
2. Se houver mudança transversal (afeta vários projetos ou o ecossistema como um todo):
   - Atualizar `memoria/sessao-atual.md` com o mesmo conjunto de informações.
   - Atualizar `memoria/000-catalogo.md` adicionando/atualizando a linha da sessão geral.

O percentual refere-se ao avanço do ciclo/tema em questão, não do repositório inteiro.

## Como usar o radar

O usuário pergunta: **"qual o radar de <tema>"** (ex: *radar de backup*, *radar de túnel*, *radar de storage*).

Ou: **"qual o radar do projeto <nome>"** (ex: *qual o radar do projeto infra*).

O agente responde listando do catálogo apropriado:

| Memoria (dia) | Título do contexto | % execução | Onde paramos (preview) | Última atualização |

## Exemplos de entrada no catálogo

| 2026-12-28 | Sessão atual — iamcflb | 100% | Ciclos 1, 2, 3 fechados (itens alcançáveis). Backup no disco Drop, `die` sem diretório vazio, IngressClass `public`, cloudflared recarrega ConfigMap, auth própria registry, registro de imagens replugável, git filter-repo, CHANGELOG.md, CI verificável. Bloqueado: branch `main` protegida (repo privado). | 2026-12-28 ~12:45 |

## Regras

- Nunca confie apenas na memória de curta duração da sessão. Sempre leia `memoria/sessao-atual.md` e `memoria/projetos/<projeto>/sessao-atual.md` ao iniciar uma sessão.
- O catálogo é a fonte de verdade para o radar; a sessão atual é a fonte de verdade para retomar o trabalho.
- Se houver divergência entre a memória e o estado real do cluster/repo, o estado real vence e a memória deve ser corrigida.
- Contexto avaliado como interessante pelo usuário deve ser registrado explicitamente na sessão atual (geral ou do projeto relevante).
