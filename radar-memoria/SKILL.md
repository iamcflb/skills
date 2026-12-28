# Skill: Radar e Memória

## Propósito

Evitar perda de contexto entre sessões. Mantém uma **memória viva** da sessão atual e um **catálogo navegável** (radar) que lista cada memória com dia, título, percentual de execução e onde parou (preview).

## Onde fica

No workspace do projeto, sob a pasta `memoria/`:

- `memoria/sessao-atual.md` — memória viva da sessão em andamento: onde paramos, o que foi feito, pendências, comandos de validação e contexto avaliado como interessante.
- `memoria/000-catalogo.md` — catálogo do radar. Cada linha é uma memória: `| AAAA-MM-DD | Título curto | % | Preview de onde parou |`.

## Protocolo de alimentação constante (obrigatório)

Antes de encerrar **qualquer sessão** — especialmente quando os tokens estiverem finalizando — o agente deve:

1. Atualizar `memoria/sessao-atual.md` com:
   - O que foi feito nesta sessão
   - Onde parou (ponto exato de retomada)
   - Pendências restantes (com status)
   - Comandos de validação para retomar
   - Qualquer contexto avaliado como interessante pelo usuário
2. Atualizar `memoria/000-catalogo.md` adicionando/atualizando a linha da sessão com dia, título, percentual de execução e preview de onde parou.

O percentual refere-se ao avanço do ciclo/tema em questão, não do repositório inteiro.

## Como usar o radar

O usuário pergunta: **"qual o radar de <tema>"** (ex: *radar de backup*, *radar de túnel*, *radar de storage*).

O agente responde listando do catálogo:

| Memoria (dia) | Título do contexto | % execução | Onde paramos (preview) |

## Exemplos de entrada no catálogo

| 2026-12-28 | Sessão atual — iamcflb | 85% | Ciclo 1 fechado (backup no disco Drop, `die` sem diretório vazio, PVC versionado). Ciclo 2: dois IngressClass resolvido (removida `nginx`, resta `public`), cloudflared recarrega ConfigMap (subPath + checksum). Pendente: auth própria do registry + Ciclo 3 (higiene de repo). `make test` 33/33. Commit `fb29ada` na branch `develop`. |

## Regras

- Nunca confie apenas na memória de curta duração da sessão. Sempre leia `memoria/sessao-atual.md` ao iniciar uma sessão.
- O catálogo é a fonte de verdade para o radar; a sessão atual é a fonte de verdade para retomar o trabalho.
- Se houver divergência entre a memória e o estado real do cluster/repo, o estado real vence e a memória deve ser corrigida.
- Contexto avaliado como interessante pelo usuário deve ser registrado explicitamente na sessão atual.
