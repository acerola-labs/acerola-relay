# Acerola Relay

Relay de conexão do [acerola-p2p](https://github.com/acerola-labs/acerola-p2p): quando dois dispositivos não
se alcançam direto, é por ele que se encontram. É feito em cima do código do relay do
[iroh](https://github.com/n0-computer/iroh) e roda em `relay.reader.acerola.app`.

## Rodar

```bash
docker compose -f relay/.config/docker/compose.yml up --build -d     # http://localhost:8080
```

Ou sem Docker, com [`cargo-make`](https://github.com/sagiegurari/cargo-make): `cd relay && cargo make run-relay`.

A imagem de cada versão é `ghcr.io/acerola-labs/acerola-relay:X.Y.Z` (amd64 e arm64).

## Desenvolver

```bash
node scripts/git/setup-git.mjs     # Git-Flow, template de commit e hooks (lefthook)
cd relay && cargo make test-all    # testes do workspace
```

## Estrutura

```
relay/          o workspace Rust, a imagem (.config/docker/) e as licenças de terceiros
relay/iroh/     código vendorizado do iroh (iroh-base, iroh-dns e iroh-relay)
scripts/        git, design, i18n e release (padrão Acerola)
.claude/        skills e hooks (padrão Acerola)
```

## Padrão

Segue o padrão Acerola: estrutura e git iguais em todo projeto. Veja `CLAUDE.md` e as skills em
`.claude/skills/`. Para contribuir, [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

[MPL-2.0](LICENSE). O código de terceiros mantém a licença de origem, em [relay/licenses/](relay/licenses/):
iroh (MIT ou Apache-2.0) e as partes derivadas da Tailscale (BSD-3-Clause).
