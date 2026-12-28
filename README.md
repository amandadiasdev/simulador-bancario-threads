# Conta bancária com múltiplos caixas

![Extrato de dois caixas que leram o saldo 1000 e depositaram 10 cada um. O saldo esperado era 1020 e o saldo final ficou em 1010.](docs/imagens/capa.png)

**Trabalho de disciplina:** trabalho individual de Sistemas Operacionais, Unipampa. Feito por Amanda Dias.

Simulador em Python que provoca uma condição de corrida entre threads e a corrige com um semáforo. Vários caixas eletrônicos operam a mesma conta ao mesmo tempo. Sem proteção, a escrita de um caixa apaga a de outro e o saldo final fica errado. Com um `Semaphore(1)`, o saldo final sai correto.

## O que o projeto faz

- Compara os dois modos, com e sem semáforo, usando as mesmas operações.
- Mede quantas execuções erram o saldo, o tamanho do erro e o tempo gasto.
- Imprime um extrato colorido de cada leitura e escrita, com uma auditoria que aponta qual escrita foi apagada e por quem.
- Roda seis cenários em sequência e grava as 130 execuções em um arquivo CSV.

## Como rodar

O programa usa apenas a biblioteca padrão do Python, então não há nada para instalar. Ele foi testado nas versões 3.14.4 e 3.14.6.

```bash
git clone https://github.com/amandadiasdev/simulador-bancario-threads.git
cd simulador-bancario-threads
python3 experimento.py
```

Para acompanhar cada leitura e escrita em uma simulação pequena:

```bash
python3 experimento.py --caixas 3 --operacoes 3 --repeticoes 1 --delay 0.001 --verbose
```

Para repetir os seis cenários do relatório:

```bash
python3 bateria.py --saida resultados/bateria.csv
```

| Opção de `experimento.py` | Padrão | Significado                                     |
| :------------------------ | -----: | :---------------------------------------------- |
| `--caixas`                |      5 | Número de threads                               |
| `--operacoes`             |    200 | Operações por caixa                             |
| `--delay`                 |      0 | Espera, em segundos, entre ler e escrever       |
| `--repeticoes`            |     10 | Execuções de cada modo                          |
| `--inicial`               |   1000 | Saldo inicial                                   |
| `--csv`                   |        | Arquivo que recebe as execuções                 |
| `--verbose`               |        | Mostra o extrato e a auditoria de cada execução |

## Como o erro acontece

Cada operação tem três passos, que são ler o saldo, calcular o novo valor e escrever o resultado. Se dois caixas leem 1000 antes que qualquer um escreva, ambos gravam 1010 e um dos depósitos se perde.

O semáforo deixa um caixa por vez executar os três passos:

```mermaid
sequenceDiagram
    participant A as Caixa 0
    participant S as Semáforo
    participant C as Conta
    participant B as Caixa 1
    A->>S: pede passagem
    S-->>A: liberado
    B->>S: pede passagem
    Note over B,S: Caixa 1 espera
    A->>C: lê 1000
    A->>C: escreve 1010
    A->>S: devolve
    S-->>B: liberado
    B->>C: lê 1010
    B->>C: escreve 1020
    B->>S: devolve
```

O interpretador do Python tem uma trava interna, a GIL (Global Interpreter Lock), que deixa uma thread executar por vez e raramente troca de thread entre a leitura e a escrita. O `time.sleep(delay)` de `conta.py` libera essa trava entre os dois passos e torna o erro fácil de observar, até com espera zero.

## Resultados

![Execuções com saldo errado em seis cenários. Sem semáforo, 54 das 55 execuções com mais de um caixa erraram. Com semáforo, nenhuma das 65 errou.](docs/imagens/resultados.png)

Sem semáforo, 54 das 55 execuções com mais de um caixa terminaram com saldo errado. Com semáforo, as 65 execuções acertaram. O cenário F tem um único caixa e não errou em nenhum modo, o que liga o erro ao acesso simultâneo.

A proteção custa tempo, porque os caixas passam a esperar na fila:

| Cenário                     | Sem semáforo (s) | Com semáforo (s) |
| :-------------------------- | ---------------: | ---------------: |
| A: 5 caixas, sem espera     |           0,0025 |           0,0032 |
| B: 5 caixas, espera de 1 ms |            0,264 |            1,306 |
| C: 2 caixas, espera de 1 ms |            0,128 |            0,254 |
| D: 20 caixas, sem espera    |            0,135 |            0,248 |
| E: 5 caixas, modo verboso   |           0,0140 |           0,0099 |
| F: 1 caixa, controle        |           0,0006 |           0,0011 |

No cenário E, o modo com semáforo foi mais rápido. A impressão do extrato tem uma trava própria e, sem semáforo, as cinco threads disputam essa trava a cada evento. Por isso, meça o tempo sem `--verbose`.

Os números são médias do [relatório](docs/relatorio-threads-semaforos.pdf), medidas com Python 3.14.6 no Ubuntu 26.04. Os tempos mudam de um computador para outro.

## Estrutura

| Arquivo          | Função                                                |
| :--------------- | :---------------------------------------------------- |
| `conta.py`       | Conta com saldo compartilhado e semáforo opcional     |
| `caixa.py`       | Trabalho de cada thread e sorteio das operações       |
| `experimento.py` | Comparação dos dois modos e tabela de resultados      |
| `log.py`         | Extrato colorido e auditoria do modo `--verbose`      |
| `bateria.py`     | Seis cenários do relatório em um único CSV            |
| `resultados.csv` | Exemplo de saída com espera de 1 ms e três repetições |

## Material de apoio

- [Relatório em PDF](docs/relatorio-threads-semaforos.pdf), com método, cenários e discussão.
- [Slides da apresentação](docs/slides-threads-semaforos.pdf).
- [Página interativa sobre threads](docs/threads-interativo.html), que abre no navegador depois de baixar o repositório.

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
