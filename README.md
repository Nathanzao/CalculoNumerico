# Cálculo Numérico

Repositório de estudos e exercícios da disciplina de Cálculo Numérico. O projeto reúne materiais das aulas, listas de revisão e exemplos práticos implementados em linguagem C.

## Conteúdo

### Implementações em C

Os programas da [Aula 3](./Aula%203) apresentam métodos numéricos para o cálculo aproximado de raízes de equações:

| Arquivo | Método | Função analisada |
| --- | --- | --- |
| `DescobrirRaiz - Exer 1.c` | Bisseção | `y - y * log(y)` |
| `DescobrirRaiz - Exer 2.c` | Bisseção | `y * exp(-y) - exp(-3)` |
| `DescobrirRaizPosFalsa- Exerc 1.c` | Posição falsa | `y - y * log(y)` |

Cada programa calcula uma aproximação da raiz dentro de um intervalo inicial e respeita um número máximo de iterações.

### Materiais de estudo

As aulas estão organizadas em diretórios por tema:

- **Aulas 2 a 6:** raiz de equações e exercícios iniciais.
- **Aulas 8 a 11:** conteúdo da segunda parte da disciplina.
- **Listas Pré-Prova:** materiais de revisão para as avaliações.

Arquivos `.pdf` podem ser consultados diretamente e arquivos `.xopp` podem ser abertos no [Xournal++](https://xournalpp.github.io/).

## Executando os exemplos

É necessário um compilador C e a biblioteca matemática do sistema. No Linux, os exemplos podem ser compilados com GCC:

```bash
cd "Aula 3"
gcc "DescobrirRaiz - Exer 1.c" -o descobrir_raiz_1 -lm
./descobrir_raiz_1
```

Para executar o segundo exemplo:

```bash
gcc "DescobrirRaiz - Exer 2.c" -o descobrir_raiz_2 -lm
./descobrir_raiz_2
```

Para executar o método da posição falsa:

```bash
gcc "DescobrirRaizPosFalsa- Exerc 1.c" -o descobrir_raiz_posicao_falsa -lm
./descobrir_raiz_posicao_falsa
```

Os programas exibem o valor aproximado da raiz no terminal.

## Estrutura do repositório

```text
Aula 2/
Aula 3/
Aula 4/
Aula 5/
Aula 6/
Aula 8 (Comeco Conteudo P2)/
Aula 9 e 10/
Aula 11/
Listas Pre-Prova/
Listas Pre-Prova P2/
```
