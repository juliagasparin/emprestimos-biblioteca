# Cenário 2: O microsserviço no CI
Commit base: 9278e33. Run analisado: #19 da main, `c3f2d4d` (03/11/2026), job "Testes de Integração e Cache" (ID 126247860586).

Evidências: `evidencias/cenario-2/cenario-2-parte-1.txt` (Blocos 1 a 18), `ci-log-job-126247860586.txt` (log sem edição), `servico-prazo-*.log` (logs do serviço local), `print-run-verde.webp` e `cenario-2-passos-6-7-pre-execucao.md` (conclusão escrita antes de rodar). Os "Blocos" citados são os do transcript.

## Método

- Sessão 1, só leitura: `ci.yaml`, log do run, código do serviço e do cliente, blame. Conclusão escrita e salva antes de executar.
- Sessão 2, local (Git Bash): reproduzi as 5 linhas do passo, subi o serviço com uvicorn na 8001 e fiz uma variante quebrada (senha do banco errada).
- Sessão 3: `pytest -m integracao` com e sem serviço, usando o log do serviço como evidência de origem.
- O Bloco 16 aparece duas vezes no transcript (09:27 e 09:51): a primeira tentativa parou na coleta por falta de `DB_PASSWORD`; vale a de 09:51.
- Os blocos locais rodaram em `70d358d`. O run (`c3f2d4d`) não é ancestral dele, mas não há diferença nos caminhos relevantes; contra o `9278e33`, a única diferença é um `.pyc` de mesmo tamanho (Bloco 5).
- Nenhum código foi alterado. O `git status` final tem 2 `.pyc` modificados (no início, 1), além do `cenario-3-diagnostico.md` modificado e de `cenario-2/` não rastreado, que são trabalho meu de documentação.

## Resposta ao cenário 2

### 1. O que o passo "Subir Servico-Prazo em Background e Aguardar" faz de fato

**O que aconteceu.** O passo (`ci.yaml` 155-162; log 559-581) roda `python main.py &` dentro de `arquitetura/`. Esse arquivo é o bootstrap do sistema principal: consulta o livro 1, imprime e termina. Não tem uvicorn nem porta. O `servico-prazo/main.py` nunca é mencionado.
- 158: inicia `arquitetura/main.py` em segundo plano. O log (581) mostra só o `print` dele, 0,4 s depois.
- 160: `curl -sf http://127.0.0.1:8001/` faz `GET /`, mas o serviço só tem `POST /calcular-prazo`. Sem saída no log.
- 161-162: 15 × `sleep 1` (15,13 s no log). O laço termina com o status do `sleep` (sempre 0), e o `-e` não pega a falha do `curl` dentro de `&&`.

A tabela linha a linha (155 a 162) está em `cenario-2-passos-6-7-pre-execucao.md` (Passo 6).

**Está certo?** Não. O nome promete subir e aguardar o serviço, mas o passo faz outra coisa.
**Por quê.** Ele roda `arquitetura/main.py`, que termina sozinho, e a espera (`curl`) não derruba o passo se falhar (detalhes no item 2).
**Como provei.** YAML e log (Blocos 2 e 6). Mesmo passo local (Bloco 12): código 0, nenhum `python` vivo, 8001 livre.
**Histórico.** São as mesmas linhas 155-162, de `37d412e` (ver item 2).
**(b) Categoria:** a mesma do item 2, aplicada a estas linhas.

### 2. Quando o passo termina, o servico-prazo está no ar?

**O que aconteceu.** Não. No CI, o log não tem linha de servidor nem saída do `curl`, e o passo ficou verde. Localmente, com o serviço de pé (Blocos 13a a 13c): `GET /` devolve 404 (o `curl -sf` sai com 22), `POST /calcular-prazo` devolve 7 e 14 com HTTP 200, e o log do serviço registra as requisições. Variante quebrada (Bloco 14): `main.py` morre com `OperationalError` e o passo termina com código 0.
**Está certo?** Não. Passo verde não mostra serviço no ar.
**Por quê.** (1) O passo nunca sobe o serviço. (2) O `GET /` falharia mesmo com o serviço funcionando. (3) Se as 15 tentativas acabam, o laço não dá erro.
**Como provei.** Porta em escuta, processo vivo, `POST` com código HTTP e log do serviço (13a a 13c); variante quebrada (14).
**Histórico.** As linhas 155-162 vêm de `37d412e` (28/09/2026), que criou o job `integracao` (blame, Blocos 7 e 8). Na época: o passo foi escrito pela IA; eu revisei sem cuidado.
**(b) Categoria:** código da IA aceito sem ler. O passo foi escrito pela IA e eu o revisei sem cuidado: o nome promete subir o `servico-prazo`, mas o comando é `python main.py` em `arquitetura/`, e ler as linhas 156-158 já mostraria isso. Fator contribuinte: não li o log do run verde, que mostra a linha 581 sem nenhuma linha de servidor; nenhuma verificação do CI falha quando o serviço não sobe (item 4).

### 3. testar_integracao_caminho_feliz prova que o sistema principal conversou com o microsserviço?

**O que aconteceu.** No CI passou (`2 passed`, log 615). O teste 1 só tem dois asserts: `== 7` e `== 14` (linhas 38 e 52). O fallback (`politica_prazo.py` 39-44) devolve os mesmos valores, e a classe remota captura qualquer `Exception` sem log (`politica_prazo_remota.py` 34-35). Os `print` "Microsserviço Online" e "conversou com o microsserviço" (linhas 24 e 54) não são verificados. Com o serviço de pé também deu `2 passed`, e o log do serviço mostra 2 `POST` (Blocos 15c e 16d).
**Está certo?** Não.
**Por quê.** Nenhum assert distingue a resposta do serviço da do fallback. O teste 2 só mostra o fallback (espião, `requests.post` trocado por erro).
**Como provei.** Código (Blocos 3, 9 e 17) e execução com serviço (Bloco 15).
**Histórico.** O teste nasceu em `4875173` (15/09/2026) com os mesmos asserts e o mesmo `print`; foi renomeado em `089c5b9` (23/09), quando entrou o teste 2; o marcador `integracao` veio em `b47a1f9` (28/09) (Blocos 7, 8 e 10). Na época: o teste foi escrito pela IA; eu revisei sem cuidado.
**(b) Categoria:** código da IA aceito sem ler. O teste foi escrito pela IA e eu o revisei sem cuidado: ler os dois asserts (linhas 38 e 52) e o `except (Exception,)` mostraria que o fallback produz os mesmos valores. Fator contribuinte: o teste não testava o que dizia; o nome e os `print` afirmam a conversa.

### 4. E se o servico-prazo nem existisse?

**O que aconteceu.** O teste passa. No CI esse é o caso (inferido): o passo nunca sobe o serviço e o log mostra `2 passed`. Localmente (Bloco 16), a saída do `pytest` é a mesma em todos os casos; o log do serviço só existe de (b) a (d):

| Situação | Passou? | Serviço recebeu requisição? |
|---|---|---|
| (a) nada escutando na 8001 (o serviço nem existia) | Sim | Não se aplica: sem serviço, sem log (16a) |
| (b) serviço de pé na 8001, `SERVICO_PRAZO_URL` apontando para porta vazia | Sim | Não (log do serviço sem requisições) (16b) |
| (c) serviço de pé na 8001, URL inválida | Sim | Não (idem) (16c) |
| (d) serviço de pé | Sim | Sim, 2 `POST` (15c e 16d) |

**Está certo?** Não. O teste não mostra o que o nome promete.
**Por quê.** O fallback devolve os mesmos valores que o serviço (item 3), então o teste fica verde com ou sem ele.
**Como provei.** Bloco 16 e leitura dos asserts (Bloco 17).
**Histórico.** Ver item 3.
**(b) Categoria:** teste que não testava o que dizia (mesma falha do item 3). Faltou rodar o teste sem o serviço e olhar o resultado: continuaria verde.

## Comparação CI × local

| Item | CI (run #19) | Local |
|---|---|---|
| Sistema e shell | `ubuntu-24.04`, `bash -e` (versão não registrada) | Windows, Git Bash 5.3.15 |
| Versões | Python 3.14.9, pytest 9.1.1 | Python 3.14.7, pytest 9.1.1 |
| Saída do passo | `Resultado da consulta: {... 'total': 0 ...}` | a mesma linha, com `'total': 1` (causa não verificada) |
| Espera do passo | 15,13 s | 47,29 s |
| `curl` da sonda | sem saída | sem saída; com serviço de pé, 404 |
| `pytest -m integracao` | `2 passed` | `2 passed`, com e sem serviço |
| Log do serviço | não existe | 2 `POST` no caso (d); sem requisição em (b) e (c) |

## O que não provei

- Que a 8001 estava fechada no CI: o log não tem checagem de porta (inferido).
- A prova dentro do CI (checagem de porta no workflow, em branch descartável): exigiria alterar o workflow.
- A versão do bash do runner: o log não a imprime.
- A causa das diferenças de tempo (15,13 s × 47,29 s no passo; 0,33 s no CI × cerca de 4,4 s no 16a e 16b do `pytest`).
- A origem das 2 modificações de `.pyc` no `git status` final.
- A causa de `total: 1` no local e `total: 0` no CI.
- A execução local não é equivalente ao runner (Windows × Ubuntu, banco local diferente).

## Achados para depois (sem corrigir)

1. O passo roda `python main.py` em `arquitetura/` em vez de subir o `servico-prazo`.
2. A sonda `GET /` não existe no serviço (404) e o laço não falha ao esgotar as 15 tentativas.
3. O teste 1 só confere 7 e 14, valores que o fallback também produz.
4. O `except (Exception,) as erro` devolve o fallback sem log; `erro` não é usada, e a linha 33 aceita qualquer JSON.
5. `politica_prazo_remota.py` importa `pytest` na linha 1.
6. O job instala o `requirements.txt` da raiz, não o do `servico-prazo`.
7. O Postgres do CI registra `FATAL: role "root" does not exist` a cada 10 s; causa não investigada.
8. O `pytest` avisa "No files were found in testpaths"; há `.pyc` versionados apesar do `.gitignore`.

## Onde usei a IA e o que conferi com meus próprios olhos

**Onde usei:** O workflow (`37d412e`) e o teste (`4875173`, `089c5b9`) analisados aqui foram escritos pela IA; eu os revisei sem cuidado. Neste diagnóstico, organizei eu o passo a passo e escrevi a conclusão dos passos 6 e 7 antes de rodar qualquer coisa. O Claude foi guia: apontou lacunas (HEAD diferente do commit base, árvore com arquivos modificados, `gh` sem login, leituras pendentes de `politica_prazo.py` e do teste 2, como provar "está no ar") sem me dar o diagnóstico, e ajudou a escrever alguns dos comandos. Três comandos meus falharam: erro de sintaxe (Bloco 6), aspas do `curl` (Bloco 13b) e, na primeira tentativa do Bloco 16 (09:27), um comando que não carregava o `.env`. Optei por não alterar o workflow para provar dentro do CI.
**O que conferi eu mesma:** Rodei todos os comandos e li as saídas dos Blocos 1 a 18; conferi no código as linhas citadas e no log do CI as linhas 559-615; conferi processo, porta e logs do serviço antes e depois de cada execução local.
