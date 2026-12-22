# Introduçõa ao aprendizado de máquina
> Finalização do [Capitulo 10](../../capitulo-10-k-vizinhos-mais-proximos/): [K-Vizinhos mais Próximos](K-vizinhos.md)

O aprendizado de máquina de máquina é uma maneira de fazer com que o seu computador fique mais inteligente. Você já viu um exemplo de aprendizado de máquina ao criar um [**sistema de recomendação**](K-vizinhos.md#sistema-de-recomendação).

## **OCR** (*Optical character recognition*)
> Reconhecimento Optical de Caracteres

OCR permite fotografar um texto fazendo com que o seu computador leia este texto a partir da imagem. 

## Filtro de Spam

Os filtros de spam utilizam outro algoritmo simples chamado de **classificador *Naive Bayes***. Assim primeiro treinamos o classificador com alguns dados.

| ASSUNTOS                                               | SPAM?      |
| ------------------------------------------------------ | ---------- |
| "Atualize sua senha"                                   | Não é spam |
| "Você ganhou 1 milhão de reais!"                       | Spam       |
| "Me envie a sua senha"                                 | Spam       |
| "O príncipe nigeriano lhe enviou 10 milhões de reais!" | Spam       |
| "Feliz aniversário!"                                   | Não é spam |

O *Naive Bayes* descobre qual a probabilidade de algo ser um spam se suas aplicações forem similares às dos [k-vizinhos](K-vizinhos.md) mais próximos.