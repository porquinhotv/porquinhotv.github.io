# CLAUDE.md

Orienta o Claude Code (claude.ai/code) neste repositório. Cada regra foi
paga com um erro real e leva a razão ao lado, para não ser desfeita por
conveniência. O detalhe vive no `README.md`, na `METODOLOGIA.md` e no código.

## O projeto

Site estático e anónimo (GitHub Pages servido do `main`, pasta `/docs`) que
conta as entrevistas exclusivas de uma figura política (o "sujeito") na
televisão portuguesa, em nove canais, de 2024 em diante, com uma prova
pública por linha; a página de Comparação põe ao lado duas outras, com as
mesmas regras. O histórico veio de um coletor Python com confirmação em
rondas; desde 2026-10-27 a manutenção é à mão, pelos formulários.

Três propriedades decidem tudo, por esta ordem, e ganham à conveniência:
1. **Fiabilidade.** Nenhum número que não venha de uma medição.
2. **Anonimato.** Nada liga o site ao autor nem a um projeto anterior.
3. **Sem contas nem chaves.** Nenhuma fonte exige credenciais; o site não
   pede nada a terceiros além do contador de visitas.

## Estrutura

```
config/porquinho.yml    critério: sujeito, canais e sinónimos, exclusões, prova de formato
config/curadoria.yml    entradas à mão (`entrevistas`), vetos (`remover`), `mesma_entrevista`
config/entrevistas.yml  registo do canal; `clipping.yml`: provas de imprensa
config/comparacao.yml   as outras duas pessoas, com `remover` próprio; `entrevistas` é a última chave
config/                 ainda fontes, humor, seo, levantamento, sondagem, gnews, pistas...
recolha/                coletor: criterio, extracao, confirmacao, armazem, entrevistas
recolha/fontes/         adaptadores: devolvem ItemBruto e não decidem nada
ferramentas/            formulários (adicionar, remover), geradores, sondas
docs/                   o site, HTML e JS sem build; bibliotecas em docs/vendor/
tests/                  unittest e fixtures/; frontend/ corre com node --test
levantamento/ sondagem/ saída das ferramentas com o mesmo nome; não é publicada
```

Fluxo: `config -> fontes -> criterio -> confirmacao -> armazem -> vetos ->
entrevistas -> docs/dados`; o que não entra vai para a quarentena com motivo.
A comparação não passa pelo coletor: o `gerar_seo` lê `config/comparacao.yml`
e escreve a página. Só PyYAML; a CI usa Python 3.12.

## Ficheiros gerados: nunca editar à mão

Muda-se a origem e regenera-se (o `--check` e os testes apanham divergências).

| Ficheiro | Gerado por | A partir de |
|---|---|---|
| `docs/dados/*.json` (entrevistas, quarentena, resumo, candidatos) | `recolha.principal` | `config/` e fontes |
| Entre `<!-- seo:head -->` e `<!-- seo:corpo -->` em index, calendario, fontes e comparacao.html (o resto do HTML é à mão); `sitemap.xml`; `robots.txt` | `gerar_seo` | `seo.yml`, `comparacao.yml`, `docs/dados` |
| `docs/metodologia.html` | `gerar_metodologia` (também chamado pelo `gerar_seo`) | `METODOLOGIA.md` |
| `docs/textos.json` | `gerar_textos` | `humor.yml` |
| `levantamento/`, `sondagem/` | ferramentas e workflows com o mesmo nome | rede |

## Workflows

Todos só por `workflow_dispatch`, nenhum agendado; todos correm a suite.

| Workflow | O que faz | Onde escreve |
|---|---|---|
| `adicionar` | pessoa, dia, canal, ligação: valida, escreve curadoria ou comparação, regenera | push direto ao `main`, publica |
| `remover` | veta provas com motivo, regenera | push direto ao `main`, publica |
| `recolha` | corre as fontes automáticas, segunda ronda se houver por confirmar | `docs/dados`, publica |
| `historico` | várias rondas com paginação funda; `repor` apaga `docs/dados` antes | `docs/dados`, publica |
| `levantamento` | sonda as páginas dos canais, o YouTube e o arquivo.pt | `levantamento/` |
| `sondagem` | testa hipóteses de paginação e de motores de busca | `sondagem/` |

**Não disparar o `recolha` nem o `historico` para regenerar dados**: correm
as fontes automáticas e publicam linhas que ninguém leu.

## Comandos

O autor usa Windows com PowerShell: comandos dados ao autor vão sempre em
PowerShell, completos de uma ponta à outra. O PyYAML está no `.venv`:
ativar com `.venv\Scripts\Activate.ps1`, senão os testes falham no import.

```powershell
python -m unittest discover -s tests -t .                          # suite Python
python -m unittest tests.test_adicionar                            # um módulo
python -m unittest discover -s tests -t . -k test_sem_travessoes   # um teste pelo nome
node --test tests/frontend/*.test.js                               # suite Node
python -m recolha.principal --fonte curadoria       # o que os formulários correm, sem rede
python -m ferramentas.gerar_seo [--check]           # se seo.yml, comparacao.yml ou docs/dados mudarem
python -m ferramentas.gerar_metodologia [--check]   # obrigatório se METODOLOGIA.md mudar
python -m ferramentas.gerar_textos [--check]        # se humor.yml mudar
python -m ferramentas.comparacao                    # fecho e contagens, não escreve
python -m ferramentas.descobrir <url>               # fonte nova: o que a página anuncia
python -m recolha.principal --fonte <id> --dry-run  # fonte nova, sem escrever
```

Última contagem (2026-11-30): **463 Python, 33 Node**. Atualizar ao mudar.

**Testar o site:** `python -m http.server -d docs 8000`, abrir
`http://localhost:8000/` (por `file://` o `fetch` de `docs/dados` falha) e
percorrer as cinco páginas: números, calendário, provas, consola sem erros.

## Git e publicação

Cada push ou merge no `main` publica o site, e os formulários fazem commits
diretos ao `main` a qualquer hora.

1. **Nunca trabalhar diretamente no `main`.** Com `git status` limpo:
   `git switch main`, `git pull` (os formulários avançam o `main`
   sozinhos), e só então `git switch -c <slug>`.
2. **Uma alteração de cada vez:** um branch, um PR, um assunto. Ler a
   configuração antes de construir: já se fez uma via nova para o que ela
   já tratava, e só se viu quando deu zero.
3. **Antes de abrir o PR:** as duas suites verdes e o site testado
   localmente. Dizer a contagem antes e depois, e porque mudou: é o único
   sinal fiável de que uma alteração entrou.
4. Um YAML mudado não regenera `docs/dados`: ou passa pelos formulários, ou
   o PR leva os dados regenerados (`recolha.principal --fonte curadoria` e
   `gerar_seo`). Se o `main` avançou entretanto, rebase sobre `origin/main`
   e regenerar outra vez, em vez de resolver conflitos em ficheiros gerados.
5. Commit antes de qualquer pull ou rebase: com alterações por commitar o
   pull recusa-se e o push diz "Everything up-to-date" sem fazer nada.
6. Formulários: simular o script real do workflow contra um remoto local
   (`git clone --bare`), com as variáveis do YAML e `GITHUB_STEP_SUMMARY`, em
   várias corridas. Apanhou dois defeitos que as suites deixavam passar.
7. Commit e push só quando o autor pedir; o merge é dele.

## Anonimato

O repositório é público e anónimo. Nada em ficheiros, commits, branches, PRs
ou issues pode identificar o autor: nomes reais, emails que não sejam o
`noreply` da conta porquinhotv, outras contas GitHub, caminhos locais com o
nome do utilizador, empregador ou clientes.
- Credenciais, email da conta e passphrase nunca entram no repositório.
- Commits com `TZ=UTC`, o `noreply` do git local do repositório, mensagens
  neutras e **sem linhas de atribuição** (`Co-Authored-By`, "Generated
  with", endereço de sessão), nem em commits nem em PRs.
- Nunca mexer no `remote`, que é SSH por um `Host` dedicado: fora dele, o
  git e o SSH usam a identidade global da máquina, que não é a do projeto.
- Não propor nada que exija conta, telemóvel ou cartão.
- Ficheiros de trabalho locais, `CLAUDE.local.md` e `.claude/settings.local.json`
  ficam fora do repositório. Pastas fora do clone: confirmar com o autor.

## Respostas e escrita

- Distinguir "verifiquei", "é a minha melhor leitura" e "não sei". A consola
  é a interface: lotes de cerca de trinta ligações, uma tecla por cada.
- **Português europeu** em código, comentários, documentação e conversa;
  **nunca travessão longo nem meio-travessão** (`test_sem_travessoes`).
- Comentários explicam porquê; uma constante medida leva o número ao lado.
- Sátira só sobre o sujeito, sempre "o porquinho", nunca "ele"; léxico de
  lama, moscas, mau cheiro, chiqueiro, pocilga. Os outros dois em tom factual.
- Nunca editar com `Get-Content`/`Set-Content` do PowerShell 5.1: deu dupla
  codificação, BOM e CRLF, e chegou ao site.

## Invariantes guardados por testes

Se um falhar, o problema é a alteração, não o teste.
- Nenhum nome editorial em Python: vivem em YAML (`test_nenhum_nome_no_codigo_python`).
- Nada pedido a terceiros exceto `cloud.umami.is` (`test_o_site_nao_pede_nada_a_terceiros`).
- Tudo em LF (`test_ficheiros_em_lf`): em CRLF a auditoria pelo git não serve.
- Nenhum documento promete tempo de emissão (`test_nenhum_documento_afirma_uma_duracao_minima`).
- Nenhum workflow agendado; voltar a agendar obriga a reescrever a
  Metodologia na mesma operação (`test_nenhum_workflow_corre_sozinho`).
- A curadoria e os formulários saltam a prova de formato e as rondas porque
  uma pessoa leu a página. Preenchidos por máquina, perdem a isenção ou a
  justificação é reescrita em todo o lado, com o custo na Metodologia.
- Formulários: campos por variáveis de ambiente, nunca `${{ }}` em `run`.

## Dados

- **Append-only.** `primeira_vez` nunca é reescrito; retirar é vetar, não
  apagar; regenerar um ficheiro de trabalho funde, nunca grava por cima.
- Nada é descartado em silêncio, e um motivo de recusa errado é tão grave
  como uma recusa indevida. Página que não respondeu não é recusada.
- Nunca inventar um número: o que não se apurou fica vazio, nunca zero nem
  estimativa. Erro por defeito é preferível: inflacionar é o pior.
- Mudar uma regra que altera classificações obriga a `historico` com `repor`
  na mesma operação, dito ao autor. Vetos e curadoria não exigem `repor`.

## O que conta e o que prova

A definição está na `METODOLOGIA.md`. Particulares não são prova e um motor
de busca é só um índice. O que já custou erros:
- **O canal lê-se do texto, nunca do domínio**: a via que o deduzia escreveu
  8 linhas, 8 erradas. Única exceção: `sic.pt` e `sicnoticias.pt`.
- **A data nunca se deduz da ligação**: identificadores datam a publicação;
  deduzir deu 4 datas erradas em 24.
- Fontes: só JSON-LD, OpenGraph e `<time>`, **nunca um seletor CSS**. Fonte
  nova: sondar, configurar, `--dry-run`, contar motivos da quarentena, ativar.

## Testes e lições

- Offline, contra `tests/fixtures/`; defeito real leva teste com a entrada
  real. Na configuração real: medir diferenças, ignorar vetadas, `.invalid`.
- Testar na dimensão de uso (quatro pedidos não dizem nada sobre trinta);
  escolher filtros pelos dados; reconciliar totais (51 passou a 59 com três
  contadas duas vezes); dados contra um facto conhecido: a leitura está
  errada até prova em contrário; confirmar no site, não na memória.
- A página de um programa nomeia o sujeito mesmo com outro convidado (74 de
  108 vetadas). Um resumo do dia seguinte parece entrevista nova.

## Defeitos conhecidos (a 2026-11-07; confirmar antes de agir)

Motivo do veto prometido em Fontes e ausente (decisão do autor); JSON-LD por
desescapar (obriga a `repor`); `LICENSE` prometido e inexistente; sem teste de encoding.
