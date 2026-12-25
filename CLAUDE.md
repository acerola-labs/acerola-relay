# Acerola Relay — regras do projeto

Relay de conexão do [acerola-p2p](https://github.com/acerola-labs/acerola-p2p), feito em cima do código do
[iroh](https://github.com/n0-computer/iroh). Roda em `relay.reader.acerola.app`.

## Regra core: mensagem de tag 🔒

Vale para toda tag deste repositório, sem exceção e sem desvio.

- A mensagem é **exatamente** `Versão X.Y.Z: <o que muda, numa frase>`, em português, para quem usa:
  `git tag -a v1.4.2 -m "Versão 1.4.2: cards clicáveis e o logo de cada app"`.
- `X.Y.Z` é o número da tag, e nada entre ele e os dois pontos.
- Nunca `[tipo](local): …`: esse formato é do commit de merge (`[merge](local): Versão X.Y.Z`), não
  da tag.

## Regra core: fluxo git 🔒

Vale para todo commit, branch, push e PR deste repositório, sem exceção e sem desvio.

- **Worktree sempre**: nada é salvo na pasta principal do projeto. Todo trabalho nasce em
  `git worktree add ../<repo>-<nome> -b feature/<nome> origin/develop`.
- **100% via PR**: `main` e `develop` não recebem commit, merge nem push direto. Tudo entra por
  pull request com base `develop`; título no mesmo formato do commit, `[tipo](local): Mensagem`.
- **Depois do merge**: apague a worktree e a branch (`git worktree remove`, `git branch -d`).
- **Imposto por código**: `scripts/git/branch-guard.sh` e `scripts/git/commit-msg.mjs`, pelo
  lefthook, bloqueiam o que fugir disso. Nunca use `--no-verify`: se bloquear, corrija a causa.

## Padrão Acerola — REGRA OBRIGATÓRIA

Antes de mexer, carregue a skill certa e siga-a:

| Vai mexer em | Skill |
|---|---|
| tela, componente, cor, fonte, ícone, peça de marca | `acerola-design` |
| nome, pasta, rota, banco, texto de tela, i18n, camada, licença | `acerola-project` |
| commit, branch, PR, issue, workflow, release | `acerola-git` |

- **Tudo que o usuário não vê é em inglês**: pastas, arquivos, rotas, identificadores, chaves,
  tabelas, colunas, modelos, logs e comentários de código.
- **i18n obrigatório**: nenhum texto de tela no código; chave em inglês e aninhada por assunto,
  sem `_`/`-` emendando contexto.
- Commit `[tipo](local): Mensagem`; locais em `acerola.config.json` (`commit.scopes`).
- **Só três branches vivas: `main`, `develop` e a de trabalho.** Juntou, apaga (local e remota).
  Outra branch só fica se quem administra pedir de forma específica.
- `node scripts/design/check-design.mjs` e `node scripts/i18n/check-i18n.mjs` precisam passar
  (hooks do Claude, `pre-commit` e CI).
- Licença MPL-2.0.

## Deste projeto

- O workspace mora em `relay/`; `relay/iroh/` é código vendorizado do iroh (local de commit `iroh`), com as
  licenças de origem em `relay/licenses/`. Mude ali só o necessário, para continuar fácil de atualizar.
- **Imagem**: a tag `vX.Y.Z` publica `ghcr.io/acerola-labs/acerola-relay` (amd64 e arm64). O deploy, as
  variáveis e os segredos são do `acerola-labs/acerola-gitops` (Argo CD no k3s), nunca daqui.
- O relay é aberto (`access = "everyone"`): os apps não mandam token.
- O que mudou no código vendorizado fica em `relay/CHANGELOG.md`; o que mudou para quem usa, no `RELEASE.md`.
- **Sem tela**: aqui não há interface nem texto para quem usa, então `design.scan` e `i18n.messages`
  ficam vazios no `acerola.config.json`. Entrou tela ou texto, as duas regras valem na hora.

## Desvios do padrão

- **`repo`** é o local de commit da configuração da raiz e de `scripts/`.
