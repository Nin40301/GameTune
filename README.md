# Ajustes no README do GameTune (Ametista)

O README atual já é bom e honesto: descreve o que o app faz, os riscos, o uso em VM e as limitações. Aplicar só os ajustes abaixo.

## 1. Esclarecer o nome logo no início

Inserir abaixo do título `# Ametista`:

```markdown
O aplicativo se chama Ametista; GameTune é o nome deste repositório.
```

Motivo: hoje quem abre o repo vê "GameTune" na URL e "Ametista" no README, sem explicação.

## 2. Adicionar uma seção de stack

Inserir após o parágrafo de apresentação, antes de "Veja a interface":

```markdown
## Stack

- **Rust** (edition 2024), workspace com 19 crates e o app desktop em **Tauri**
- Interface com monitor Rust separado e CLI própria (`ametista-cli`)
- `unsafe_code` proibido no workspace; testes e benchmark inclusos
- Licença Apache-2.0
```

## 3. Adicionar uma seção curta de desenvolvimento

Inserir antes de "Limitações e licença":

```markdown
## Desenvolvimento

```powershell
cargo build -p ametista-cli --locked --offline
target/debug/ametista-cli.exe --profile safe --dry-run --json
```

Sem flags, a CLI é somente leitura: nenhum ajuste é aplicado sem `--apply --confirm`. Guia completo em [docs/dev/build.md](docs/dev/build.md).
```

## 4. Manter como está

- Avisos de alfa, uso em VM descartável com snapshot, simulação antes de aplicar, desfazer pelo histórico e guia de recuperação: não mexer, são o ponto forte da descrição.
- Não prometer instalador final nem versão estável: a distribuição ainda está em preparação, como o README já diz.
