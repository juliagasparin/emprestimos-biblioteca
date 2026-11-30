# Cenário 4: O README como prova
Commit base: `c3f2d4d` (main = origin/main). A Parte A usa o `faab52a`, o commit da Etapa 4 do enunciado.

Transcrição completa (Blocos 1 a 28): `evidencias/cenario-4/cenario-4.txt`. Ambiente: Windows 11, PowerShell 5.1, Python 3.14.7, pytest 9.1.1. Nenhum código do projeto foi alterado.

## Método

- **Parte A:** worktree do `faab52a` fora do repositório, removido ao fim.
- **Parte B:** li as seções "Testado localmente" das Etapas 4 e 7 na `origin/main`, numerei as 10 afirmações e escrevi a conclusão antes de executar nada (Blocos 9 e 13). Depois cloneei o GitHub em pasta nova, fiz checkout do SHA da main, criei um venv novo e reproduzi na ordem Etapa 4, depois Etapa 7.
- **Critérios:** *reproduzida* = mesmo resultado literal; *parcial* = mesmo resultado só com desbloqueio; *não reproduzida* = resultado diferente ou impossível.
- **Alterações no ambiente:** `pip install -r requirements.txt` no venv do clone (o README não manda) e uma reserva de teste inserida e removida no banco local (Bloco 26).

---

## Parte A: pytest no `faab52a` contra o README desse commit

**O que aconteceu.** Em `arquitetura\`, rodei `python -m pytest teste/ -v` (comando do README sem o `+` inicial). A saída termina em `7 passed in 0.07s`, sem falhas nem testes pulados. O README do mesmo commit afirma:
- Etapa 3 (linhas 144 a 146): "7 testes cobrem ... todos passando."
- Etapa 4 (linhas 189 a 191): "9 testes (os 7 da Etapa 3 + 2 novos: prazo encurta com fila, prazo padrão sem fila). Todos passando."

**Está certo?** Não, para a Etapa 4: 7 testes reais contra 9 afirmados. A afirmação da Etapa 3 (7) bate. Os dois testes novos que o README cita não existem nesse commit.

**Histórico.** `git blame` no README do commit: "7 testes" (144-146) é do `66a2f60a` (12/08) e "9 testes" (189-191) é do próprio `faab52a` (13/08). `git log -S"9 testes"` até a main devolve só o `faab52a`: o número nasceu nesse commit. Na main, as linhas do texto foram reescritas depois (Bloco 27: `089c5b93`, 23/09, e `4d319066`, 01/10), mas o "9" continuou o mesmo, sem ser conferido de novo.

**(b) Categoria: faltou rodar e olhar o resultado.** A linha final do pytest (`7 passed`) não foi comparada com o número do README. A verificação que teria pegado: rodar o pytest no commit e comparar a contagem da última linha com a frase do README antes de commitar. Não aconteceu porque o número foi escrito em texto corrido ("Todos passando"), sem colar a saída.

---

## Parte B: afirmações das Etapas 4 e 7 na main (`c3f2d4d`)

### Tabela de comparação

| # | Afirmação (README, main) | Resultado | O que mostra e o que falta |
|---|---|---|---|
| 1 a 3 | 9 testes (os 7 da Etapa 3 + "prazo encurta com fila" + "prazo padrão sem fila"); "todos passando"; "a troca de estratégia não quebrou a invariante da Etapa 3" | **Parcial** | Comando literal: `collected 9 items / 1 error`, 0 executados, porque `testar_expiracao_manual.py` exige `DB_PASSWORD` já no import (Bloco 16). Com `--ignore=teste/testar_expiracao_manual.py` (desbloqueio): `9 passed in 4.25s`. O número fecha, a composição não: são os 7 unitários mais `testar_integracao_caminho_feliz` e `testar_integracao_fallback_indisponivel`, da Etapa 6. A invariante é interpretação: os 7 testes passam, mas nenhum cita `PrazoComFilaDeReserva` (Bloco 11). Falta fora do README: `pip install -r requirements.txt` e `DB_PASSWORD` (ou ignorar o script). |
| 4 | Worker sobe com `--pool=solo` no Windows (325-327, 360) | **Parcial** | Comando literal falha: `-B option does not work on Windows. Please run celery beat as a separate service` (Blocos 20 e 22, com o `celery` do PATH, que é do Python global, e com o do venv); nos dois casos o `taskkill` não encontrou o processo (já tinha encerrado) e o stderr trouxe só a mensagem de erro. Sem `--beat` o worker sobe, conecta no Redis, lista `tarefas.expirar_reservas` e chega a `ready` (Bloco 26). Falta fora do README: Redis, `.env`, dependências, venv ativo e o beat como serviço separado, que não foi executado. |
| 5 | Task "disparada via `.delay()`" | **Parcial** | O README não diz qual task nem como disparar; `testar_expiracao_manual.py` não usa `.delay()`. Com script meu (fora do repositório), `task_expirar_reservas.delay()` terminou em `SUCCESS` com resultado `[11]` (Bloco 26). |
| 6 | Reserva muda de `AGUARDANDO_RETIRADA` para `EXPIRADA`, confirmado via `psql` | **Parcial** | `psql` mostra `AGUARDANDO_RETIRADA` antes e `EXPIRADA` depois; o log do worker mostra `Reservas expiradas: [11]` (Bloco 26). Desbloqueios fora do repositório: reserva semeada por INSERT (`notificado_em` há 72 h), worker sem `--beat`, disparo da task, `psql` pelo caminho completo e banco da minha máquina. |
| 7 e 8 | 1ª consulta ~2,05 s (Postgres) e 2ª consulta ~0,0012 s (Redis) | **Parcial** | 2,0945 s e 0,0009 s (Bloco 21), mesma ordem de grandeza. Dependem de Postgres, Redis, schema e dados do livro 1, que o repositório não cria. O script não tem atraso artificial; a origem dos ~2 s não foi verificada. |
| 9 | Empréstimo dispara invalidação (chave removida) | **Não reproduzida** | O script chama `invalidar_disponibilidade(livro_id_teste)` direto (linha 61) e imprime "Cache invalidado com sucesso!". Não faz empréstimo e não confere se a chave sumiu do Redis. |
| 10 | Consulta seguinte volta a ser miss, "confirmando dado atualizado" | **Não reproduzida** | As três consultas imprimem o mesmo resultado (`total 1, disponiveis 0, em_estoque False`); o script não imprime hit ou miss e não tem `assert`. Os 0,0023 s da 3ª consulta não distinguem miss de hit, e nada muda entre as consultas. |

### Afirmações que falharam

#### F1. Itens 1 a 3: o comando de teste da Etapa 4

**Está certo?** Não como está escrito. "Todos passando" não se reproduz literalmente, e o 9 só aparece com desbloqueio e com testes diferentes dos descritos.

**Por quê.** O `arquitetura/pytest.ini` coleta `test_*.py`, `testar_*.py` e `teste_integracao_*.py`. O `testar_expiracao_manual.py` levanta `ValueError` no nível do módulo quando falta `DB_PASSWORD`, e isso interrompe a coleta inteira. Os 2 testes além dos 7 vêm de `teste_integracao_prazo_remoto.py`, não da Etapa 4.

**Histórico.** `teste_integracao_prazo_remoto.py` entrou no `4875173` (15/09, Etapa 6), `testar_expiracao_manual.py` no `089c5b9` (23/09, Etapa 7) e `pytest.ini` no `7f85146` (28/09). O número "9 testes" nasceu no `faab52a` (13/08), embora as linhas atuais da main sejam do `089c5b93` e do `4d319066` (Bloco 27). Então a divergência vem de mudanças posteriores à Etapa 4, e não só de lacuna de documentação.

**(b) Categoria: faltou rodar e olhar o resultado.** A verificação que teria pegado: rodar o comando literal em clone novo, sem variáveis de ambiente, depois de mexer no `pytest.ini`, e olhar a linha final. Não aconteceu porque, na minha máquina, o `DB_PASSWORD` do `.env` costuma estar na sessão (não verifiquei).

#### F2. Item 4: `--beat` com `--pool=solo` no Windows

**Está certo?** Não. O README afirma `--pool=solo (Windows)` e manda `--beat` no mesmo comando.

**Por quê.** O Celery recusa `--beat` no Windows e pede o beat como serviço separado; o README não diz isso.

**Histórico.** `git log -S"--beat"` e `-S"--pool=solo"` no README devolvem o mesmo commit, `089c5b9` (23/09, Etapa 7): as duas opções entraram juntas, e o comando falha desde a origem.

**(b) Categoria: faltou ler o log.** Não há registro de que o comando literal tenha sido rodado e lido. A verificação que teria pegado: rodar o comando do README tal como escrito e ler a primeira linha do erro.

#### F3. Itens 5 e 6: `.delay()` e a reserva expirada

**(b) Categoria: lacuna de documentação.** O resultado descrito acontece, mas só reproduz quem já sabe o que fazer: o repositório não traz seed, comando de disparo, comando `psql` de conferência nem docker-compose. A verificação que teria pegado: um clone novo seguindo só o README. Não aconteceu porque o README foi escrito a partir da minha máquina, onde banco, Redis e dados já existiam.

#### F4. Itens 9 e 10: invalidação e miss no cache

**Está certo?** Não. O README descreve um empréstimo que dispara a invalidação e um dado atualizado depois do miss; o script não faz nenhuma das duas coisas.

**Por quê.** O script não executa empréstimo, não consulta a chave no Redis, não imprime hit ou miss e não tem `assert`. A mensagem de sucesso não depende do resultado.

**(b) Categoria: teste que não testava o que dizia.** Um script manual sem `assert`, como no Cenário 1. A verificação que teria pegado: um `assert` sobre o valor esperado e a conferência da chave no Redis depois do empréstimo. Não aconteceu porque a validação observou tempos, e não o conteúdo.

---

## O que não provei

- **A origem do "9 testes" do `faab52a`:** não há registro de onde o número veio.
- **Um ambiente realmente limpo:** Postgres, Redis, schema e dados são da minha máquina.
- **O caminho feliz "via microsserviço":** o `servico-prazo` não foi subido, então só vi os testes de integração passarem pelo fallback (o `except (Exception,)` devolve o fallback em qualquer erro).
- **A origem dos ~2,05 s, o miss real da 3ª consulta e a remoção da chave:** não medi nem consultei o Redis.

## Onde usei a IA e o que conferi com meus próprios olhos

**Onde usei:** o Claude me ajudou a organizar o plano em passos, corrigiu meus comandos de PowerShell e apontou lacunas depois de cada saída.

**O que conferi eu mesma:** rodei todos os comandos e li cada saída, e escrevi a conclusão pré-execução (Blocos 9 e 13) antes de executar. Conferi o `7 passed` no `faab52a`, os `git blame` e `git log -S`, o `9 collected, 1 error` e o `9 passed`, a falha do `--beat`, o `psql` antes e depois da reserva 11 e os tempos do `testar_cache_fluxo.py`.
