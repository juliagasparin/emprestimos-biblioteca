# Cenário 2 - Passos 6 e 7 (pré-execução)

Escrito antes de qualquer execução da Sessão 2. Fontes: `ci.yaml` (Bloco 2), código lido (Blocos 3 e 4), log do job 126247860586 (Blocos 5, 6 e 7), blame e diffs (Blocos 7 e 8). Rótulos: **Visto** (YAML, log ou código lido), **Inferido** (deduzido do que foi visto), **A provar** (Sessões 2 e 3).

## Passo 6 - Análise linha a linha (YAML ↔ log)

Job `integracao`, passo das linhas 155-162 do `ci.yaml`. No log, esse passo ocupa as linhas 559-581; o passo seguinte começa na linha 582.

| YAML | O que faz de fato | O que o log mostra |
|---|---|---|
| 155 `name: Subir Servico-Prazo em Background e Aguardar` | Só um rótulo. Não executa nada. | O nome não aparece no log baixado: a coluna do passo é `UNKNOWN STEP` em todas as linhas. O grupo se chama `Run python main.py &` (559). |
| 156 `working-directory: arquitetura` | O passo roda dentro de `arquitetura/`. Logo, `python main.py` é `arquitetura/main.py`, não `servico-prazo/main.py`. | O log não imprime o diretório. A linha 581 (`Resultado da consulta: {...}`) é o texto do `print` da linha 53 de `arquitetura/main.py`. `servico-prazo/main.py` não tem `print`. |
| 157 `run: \|` | Bloco de várias linhas executado por bash com `-e`. | 565: `shell: /usr/bin/bash -e {0}`. 560-564: as 5 linhas do script. 566-579: variáveis de ambiente. |
| 158 `python main.py &` | Inicia `arquitetura/main.py` em segundo plano; o script segue sem esperar. Esse arquivo lê o ambiente, conecta no Postgres e no Redis, consulta o livro 1, imprime e termina (linhas 50-53). Não tem uvicorn, nem `app`, nem porta. | 581: o resultado da consulta aparece 0,4 s depois do início do passo (35.351 -> 35.756). Nenhuma linha de servidor (busca 7b: `uvicorn` só aparece em `pip install`). |
| 159 `for i in {1..15}; do` | Abre um laço de 15 tentativas. | Sem linha própria. |
| 160 `curl -sf http://127.0.0.1:8001/ && break` | Faz `GET /` na porta 8001. `-s` esconde mensagens, `-f` falha em HTTP >= 400. Se responder, sai do laço. O `servico-prazo` só define `POST /calcular-prazo` (`main.py`, linha 21), então `GET /` não casa com rota nenhuma. | Nenhuma saída do `curl` entre as linhas 581 e 582. Num sucesso, o corpo da resposta apareceria. |
| 161 `sleep 1` | Espera 1 s entre as tentativas. | Do início do passo (35.351) ao próximo passo (50.483) passam 15,13 s, tempo de 15 tentativas com 1 s cada. |
| 162 `done` | Fim do laço. O status do `for` é o do último comando executado (`sleep 1`, que dá 0). Como `curl ... && break` está numa lista `&&`, o `-e` não encerra o passo quando o `curl` falha. | O passo seguinte começa em 50.483 sem erro, e o job termina em `success`. |

- **Visto:** as colunas do YAML, o texto do log e o código de `arquitetura/main.py`.
- **Inferido:** a linha 581 vir do `main.py` (pelo texto); o `curl` nunca ter tido sucesso (sem saída e 15,13 s); `GET /` falhar no serviço (só pelas rotas do código).
- **A provar:** `GET /` no serviço real (Sessão 2).

## Passo 7 - Conclusão pré-execução

**Ao fim do passo, o `servico-prazo` está no ar?** Não há nada que indique que sim.
- O passo roda `arquitetura/main.py`, que termina sozinho e não sobe servidor.
- A única referência a `8001` no CI é o `curl` da linha 160 (`git grep`). `git log -S"servico-prazo"` no `ci.yaml` não retorna nada.
- O log não tem linha de servidor.
- A sonda `GET /` não casa com a rota do serviço.
- O passo ficou verde porque o laço termina com o status do `sleep` e o `-e` não vê a falha do `curl`.
- **Visto:** tudo acima. **Inferido:** o laço ter esgotado as 15 tentativas.
- **A provar:** não existe checagem de porta no log, então "a 8001 estava fechada no CI" não foi observado. Vai para a Sessão 2.

**Como provaria que está no ar.** (1) Porta 8001 em escuta; (2) o processo iniciado ainda vivo depois do passo; (3) uma requisição `POST /calcular-prazo` com `tem_reserva_pendente` verdadeiro e falso, conferindo código HTTP 200, corpo 7 e 14 e o código de saída do cliente; (4) o log do próprio serviço registrando essas requisições. (1) e (2) mostram que algo escuta; (3) e (4) mostram que é o `servico-prazo` respondendo.

**`testar_integracao_caminho_feliz` mostra que o sistema principal conversou com o microsserviço?** Não.
- O teste usa `requests` de verdade (`cliente_http=requests`, linhas 32 e 46), mas só confere `dias == 7` e `dias == 14` (linhas 38 e 52).
- A classe remota captura qualquer `Exception` e devolve o resultado do fallback (`politica_prazo_remota.py`, linhas 34-35).
- Nenhum `assert` distingue a resposta do serviço da resposta do fallback.
- A frase "O sistema principal conversou com o microsserviço" (linha 54) é só um `print`.
- **Visto:** o código acima. **Inferido:** o teste não distingue serviço de fallback.

**E se o `servico-prazo` não existisse?** Provavelmente o teste passaria.
- O CI é esse caso: o log mostra `2 passed` (linha 615) num run em que, pelo primeiro item, não havia serviço respondendo.
- **Inferido:** passaria. **A provar:** rodar com e sem serviço (Sessão 3).

## Pendências de leitura (registradas antes de rodar)

1. `dominio/politica_prazo.py` ainda não foi lido. Quem sustenta "o fallback devolve 7 e 14" é só o docstring da classe remota (linha 9) e os comentários do teste. Até a leitura, a resposta de "e se não existisse?" é hipótese.
2. O teste 2 (`testar_integracao_fallback_indisponivel`) não foi lido. Ele também entrou nas 2 seleções do pytest (linha 605).
3. `git show` de `4875173` e `089c5b9` (Histórico) ainda não foi feito.

## Complemento de 16/11/2026 - leituras pendentes (Blocos 9 e 10, só leitura)

O texto acima não foi alterado.

1. `dominio/politica_prazo.py` (linhas 25-44): `PrazoComFilaDeReserva` devolve 7 com reserva pendente e 14 sem (padrões nas linhas 32-33). O fallback dá os mesmos valores que o serviço. A conclusão do passo 7 se mantém; "e se não existisse" passa de hipótese a **Inferido**, agora sustentado pelo código. A execução fica para a Sessão 3.
2. Teste 2 (linhas 56-95): troca `requests.post` por um `ConnectionError`, espia o fallback (`assert_called_once_with(1, 10)`) e confere 7. Não usa rede e passa com ou sem serviço. O teste 1 não tem espião nem outra verificação de origem.
3. Histórico: o teste nasceu em `4875173` (15/09/2026, Etapa 6) com os mesmos asserts 7 e 14, o mesmo fallback e o mesmo `print` "conversou com o microsserviço", sem marcador e sem teste de fallback. O `try/except Exception` da classe remota vem do mesmo commit (blame do Bloco 7). Em `089c5b9` (23/09, Etapa 7) a função foi renomeada para `testar_integracao_caminho_feliz` com o corpo igual (só mudou o título impresso) e o teste 2 foi acrescentado. O marcador `integracao` entrou em `b47a1f9` (28/09).

