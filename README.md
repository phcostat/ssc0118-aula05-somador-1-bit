# Aula 05 — Somador completo (1 bit)

Projeto prático da disciplina **SSC0118 — Sistemas Digitais** (ICMC-USP), desenvolvido no Intel Quartus Prime para a placa DE0-CV (Cyclone V 5CEBA4F23C7).

## O que o circuito faz

Somador completo (full adder) de 1 bit: soma A + B + Cin gerando S (soma) e Cout (carry out). Depois reutilizado como bloco (Block Symbol) no somador de palavras da Aula 06.

## Arquivos

- `aula05.bdf`
- `aula05.qpf`
- `aula05.qsf`
- `relatorio.txt`
- `README.md` — este arquivo
- `.gitignore` — ignora arquivos gerados pelo Quartus

O relatório completo da aula, com objetivo, lógica utilizada e mapeamento de pinos, está em [`relatorio.txt`](relatorio.txt).

## Como abrir

Abra o arquivo `.qpf` no Quartus Prime, compile o projeto e grave na placa DE0-CV. Os arquivos gerados de compilação (`db/`, `output_files/` etc.) não são versionados.

## Autor

Pedro Henrique Costa Teixeira — graduando em Ciências de Computação no ICMC-USP.
