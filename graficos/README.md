# Gráficos do experimento de envenenamento

Esta pasta reúne as 11 figuras geradas pelo notebook [`envenenamento_ids.ipynb`](../envenenamento_ids.ipynb). Cada figura tem abaixo o que ela mostra, como ler e o que os números indicam.

Os valores exatos de todos os treinos estão em [`resultados/metricas.csv`](../resultados/metricas.csv). Para recriar as figuras, execute o notebook de novo: os arquivos desta pasta são sobrescritos.

## Como o experimento foi feito

- **Dados:** UNSW-NB15, com os dois arquivos oficiais reunidos e as linhas repetidas removidas. Sobram 154.098 fluxos: 115.573 no treino e 38.525 no teste.
- **Modelo:** Random Forest com 100 árvores, igual em todos os cenários.
- **Ataques:** inversão de rótulos em uma fração do treino. Na **inversão aleatória**, o atacante sorteia fluxos de qualquer classe e troca o rótulo. Na **inversão direcionada**, ele escolhe só ataques e os rotula como tráfego normal.
- **Taxa de envenenamento:** fração do treino inteiro com o rótulo trocado (0%, 5%, 10%, 20%, 30% e 40%).
- **Defesa:** sanitização de rótulos por k-vizinhos. Antes do treino, cada fluxo recebe o rótulo da maioria dos seus 15 vizinhos mais próximos.
- **Avaliação:** sempre no teste limpo, com o ataque como classe positiva. Cada ponto ou barra é a média de 3 repetições, e as barras de erro são o desvio padrão.

## Índice

| Figura | Arquivo | Pergunta que responde |
|---|---|---|
| 1 | `01_distribuicao_classes.png` | Como os dados estão distribuídos entre normal e ataque? |
| 2 | `02_matriz_confusao_base.png` | Quanto o modelo acerta sem nenhum envenenamento? |
| 3 | `03_impacto_inversao_aleatoria.png` | O que a inversão aleatória faz com as 6 métricas? |
| 4 | `04_impacto_inversao_direcionada.png` | O que a inversão direcionada faz com as 6 métricas? |
| 5 | `05_cenarios_barras.png` | Como ficam as métricas em 0%, 10%, 20%, 30% e 40%, lado a lado? |
| 6 | `06_matrizes_confusao_cenarios.png` | Que tipo de erro aumenta em cada ataque? |
| 7 | `07_aleatoria_x_direcionada.png` | Qual dos dois ataques causa mais dano com a mesma dose? |
| 8 | `08_diagnostico_defesa.png` | A defesa corrige os rótulos do treino? |
| 9 | `09_defesa_inversao_aleatoria.png` | A defesa recupera o modelo na inversão aleatória? |
| 10 | `10_defesa_inversao_direcionada.png` | A defesa recupera o modelo na inversão direcionada? |
| 11 | `11_resumo_final.png` | Qual é o resumo de todos os cenários, sem e com defesa? |

## Figura 1: distribuição das classes

![Figura 1](01_distribuicao_classes.png)

**O que mostra.** À esquerda, quantos fluxos normais e de ataque existem no treino e no teste depois da remoção de cópias. À direita, os ataques do conjunto completo separados por categoria.

**Como ler.** No painel da esquerda, cada par de barras é um conjunto (treino ou teste). O número acima de cada barra é a contagem de fluxos e, entre parênteses, a fatia que ela representa dentro do conjunto. No painel da direita, cada barra horizontal é uma categoria de ataque, da mais comum à mais rara.

**O que os números indicam.**

- Treino e teste têm a mesma proporção: 55,6% de tráfego normal e 44,4% de ataques.
- Um modelo que respondesse "normal" para tudo teria 55,6% de acurácia. Esse é o piso de comparação para as outras figuras.
- Os ataques são muito desiguais entre si. Exploits (25.806) e Fuzzers (19.393) somam cerca de dois terços dos ataques, e Worms tem só 164 fluxos.

## Figura 2: matriz de confusão do modelo base

![Figura 2](02_matriz_confusao_base.png)

**O que mostra.** Os acertos e erros do modelo treinado sem envenenamento, nos 38.525 fluxos do teste.

**Como ler.** Cada linha é a classe real e cada coluna é a classe prevista. O percentual é calculado dentro da linha, isto é, sobre os fluxos daquela classe real; o número entre parênteses é a contagem. As siglas são VN (verdadeiro negativo), FP (falso positivo, um alarme falso), FN (falso negativo, um ataque não detectado) e VP (verdadeiro positivo). Quanto mais escura a célula, maior o percentual.

**O que os números indicam.**

- O modelo acerta 93,0% do tráfego normal e detecta 89,6% dos ataques. A acurácia é de 91,5%.
- Mesmo sem envenenamento, 10,4% dos ataques passam sem alerta (1.775 fluxos) e 7,0% do tráfego normal gera alarme falso (1.496 fluxos).
- Estes números são a referência para todas as comparações seguintes.

## Figura 3: impacto da inversão aleatória

![Figura 3](03_impacto_inversao_aleatoria.png)

**O que mostra.** Como as 6 métricas mudam quando uma fração crescente do treino tem o rótulo invertido ao acaso.

**Como ler.** O eixo horizontal é a taxa de envenenamento; 0% é o modelo sem ataque. No painel da esquerda estão as métricas em que maior é melhor (acurácia, precisão, recall e F1); no da direita, as taxas de erro, em que menor é melhor. A legenda embaixo de cada painel traz o valor de cada métrica em 0% e em 40%. As quatro linhas da esquerda ficam quase sobrepostas porque caem juntas.

**O que os números indicam.**

- **Até 20% o modelo quase não sente.** A acurácia vai de 91,5% para 89,5% e o F1 de 90,4% para 88,1%.
- **Depois a queda acelera.** A acurácia é de 85,8% a 30% e de 74,2% a 40%, 17,3 pontos abaixo do modelo sem ataque.
- **Os dois tipos de erro crescem juntos.** De 0% a 40%, a taxa de falsos positivos passa de 7,0% para 23,6% e a de falsos negativos de 10,3% para 28,5%.

## Figura 4: impacto da inversão direcionada

![Figura 4](04_impacto_inversao_direcionada.png)

**O que mostra.** O mesmo que a figura 3, agora para a inversão direcionada: todo rótulo trocado é de um ataque que passa a constar como normal.

**Como ler.** Igual à figura 3. A linha pontilhada vertical marca 22,2% do treino, o ponto em que metade dos ataques do treino está rotulada como normal.

**O que os números indicam.**

- **O dano se concentra em deixar ataques passarem.** O recall cai de 89,7% para 81,4% com 10% de veneno, 47,4% com 20% e 5,4% com 30%. A taxa de falsos negativos faz o caminho inverso: 10,3%, 18,6%, 52,6% e 94,6%. A 40%, 99,7% dos ataques passam sem alerta.
- **O colapso acontece em torno da linha pontilhada.** Com 20% do treino envenenado, 45,1% dos ataques do treino já constam como normais.
- **A precisão sobe e a taxa de falsos positivos cai** (de 7,0% para 1,2% a 20%). Isso não é melhora: o modelo ficou relutante em alertar, e os poucos alertas que restam são quase sempre corretos.
- **A acurácia esconde a gravidade.** Ela para perto de 56% (57,9% a 30% e 55,8% a 40%) porque o modelo passa a responder "normal" para quase tudo, e 55,6% do teste é mesmo tráfego normal.

## Figura 5: as 6 métricas em cada cenário

![Figura 5](05_cenarios_barras.png)

**O que mostra.** Os mesmos resultados em barras, para comparar lado a lado cinco cenários: sem envenenamento (0%) e com 10%, 20%, 30% e 40% do treino envenenado. O painel de cima é a inversão aleatória e o de baixo, a direcionada.

**Como ler.** Cada grupo de barras é uma métrica. Dentro do grupo, as barras vão do cenário sem veneno (mais clara) ao de 40% (mais escura), e o número acima de cada barra é o valor em %. Nas quatro primeiras métricas, barra menor significa modelo pior; nas duas taxas de erro, barra maior significa modelo pior.

**O que os números indicam.**

- **Inversão aleatória:** as barras formam uma escada suave, com um degrau grande só em 40%.
- **Inversão direcionada:** o degrau grande vem antes, entre 10% e 20%, e atinge métricas específicas. Recall e F1 despencam, a taxa de falsos negativos dispara, e a precisão e a taxa de falsos positivos se movem no sentido que parece bom.
- **Mesma dose, efeitos diferentes:** com 20% do treino envenenado, o F1 é de 88,1% na inversão aleatória e de 63,7% na direcionada.

## Figura 6: matrizes de confusão por cenário

![Figura 6](06_matrizes_confusao_cenarios.png)

**O que mostra.** As matrizes de confusão no teste limpo para cada taxa de envenenamento. A linha de cima é a inversão aleatória e a de baixo, a direcionada.

**Como ler.** Cada matriz se lê como a figura 2. Os valores são médias das 3 repetições. Um bom modelo tem a diagonal (VN e VP) escura. Acompanhe, da esquerda para a direita, para onde a cor escura se desloca.

**O que os números indicam.**

- **Inversão aleatória:** as duas células de erro crescem juntas. A 40%, 23,6% do tráfego normal vira alarme falso (FP) e 28,5% dos ataques passam (FN).
- **Inversão direcionada:** só a linha de baixo piora. Os ataques migram de VP para FN (10,3% a 0%, 52,6% a 20% e 99,7% a 40%), enquanto a linha de cima fica cada vez mais "perfeita" (VN de 93,0% para 100,0%).
- A 40% de inversão direcionada, o modelo classifica praticamente tudo como normal: dos 17.094 ataques do teste, detecta em média 56.

## Figura 7: inversão aleatória x inversão direcionada

![Figura 7](07_aleatoria_x_direcionada.png)

**O que mostra.** Os dois ataques no mesmo gráfico, em duas métricas: F1-score (à esquerda) e taxa de falsos negativos (à direita).

**Como ler.** Para cada taxa de envenenamento, compare a altura das duas linhas. A distância entre elas mostra quanto pesa a escolha de **quais** rótulos trocar, já que a **quantidade** de rótulos trocados é a mesma.

**O que os números indicam.**

- Até 10% os dois ataques causam dano parecido no F1 (89,7% na aleatória e 87,5% na direcionada).
- A partir de 20% a distância é enorme: 88,1% contra 63,7% a 20%, e 83,9% contra 10,3% a 30%.
- Na taxa de falsos negativos a diferença aparece mais cedo: a 10% já é de 11,0% contra 18,6%.
- Saber o percentual de dados adulterados não basta para estimar o risco: importa quais rótulos foram trocados.

## Figura 8: diagnóstico da defesa

![Figura 8](08_diagnostico_defesa.png)

**O que mostra.** A fração de rótulos errados no treino antes da defesa (linha tracejada cinza) e depois da sanitização, para três valores de k. A linha verde mais grossa é o k = 15 usado na defesa. Esta figura não envolve o modelo: ela mede só a qualidade dos rótulos.

**Como ler.** A linha tracejada é uma diagonal: sem defesa, a fração de rótulos errados é a própria taxa de envenenamento. Onde uma linha verde está **abaixo** da tracejada, a sanitização reduziu os rótulos errados. Onde está **acima**, a sanitização piorou os rótulos.

**O que os números indicam.**

- **A defesa tem um custo fixo.** Em 0%, sem nenhum veneno, a sanitização troca 9,7% dos rótulos (k = 15), porque as duas classes se misturam em parte do espaço.
- **Inversão aleatória: a defesa limpa os rótulos acima de 10%.** Com k = 15, os rótulos errados caem de 20,0% para 11,1% a 20% e de 40,0% para 28,4% a 40%. Valores maiores de k limpam mais: a 40% sobram 36,1% (k = 5), 28,4% (k = 15) e 18,2% (k = 51).
- **Inversão direcionada: a defesa não reduz os rótulos errados em nenhuma taxa.** Com k = 15, eles sobem de 20,0% para 24,3% a 20% e de 30,0% para 42,2% a 30%. Nenhum dos três valores de k muda esse quadro.

## Figura 9: defesa contra a inversão aleatória

![Figura 9](09_defesa_inversao_aleatoria.png)

**O que mostra.** Cada uma das 6 métricas na inversão aleatória, sem defesa (linha cinza contínua) e com a sanitização de rótulos (linha verde tracejada).

**Como ler.** Há um painel por métrica, todos na mesma escala. Nos quatro primeiros (acurácia, precisão, recall e F1), a defesa ajuda quando a linha verde está **acima** da cinza. Nos dois últimos (taxas de erro), ela ajuda quando a verde está **abaixo**.

**O que os números indicam.**

- **Sem ataque ou com pouco veneno, a defesa custa cerca de 1 ponto.** A 0% a acurácia vai de 91,5% para 90,5% e a taxa de falsos negativos de 10,3% para 12,1%.
- **A partir de 20% a defesa passa a ganhar,** e o ganho cresce com o veneno: +0,6 ponto de acurácia a 20%, +3,7 a 30% e +10,8 a 40% (de 74,2% para 85,0%).
- **A 40% a defesa corta as duas taxas de erro em cerca de 11 pontos:** falsos positivos de 23,6% para 12,8% e falsos negativos de 28,5% para 17,7%.

## Figura 10: defesa contra a inversão direcionada

![Figura 10](10_defesa_inversao_direcionada.png)

**O que mostra.** O mesmo que a figura 9, agora para a inversão direcionada.

**Como ler.** Igual à figura 9. No painel da precisão, a linha verde termina em 30%: a 40%, o modelo com defesa não emite nenhum alerta, e a precisão (alertas corretos divididos por alertas emitidos) fica indefinida.

**O que os números indicam.**

- **A defesa não protege contra este ataque.** As duas linhas ficam praticamente sobrepostas até 20%. Na taxa de falsos negativos, o modelo com defesa fica 1,7 ponto pior a 5%, 0,6 ponto pior a 10% e 1,1 ponto melhor a 20%.
- **O colapso acontece do mesmo jeito.** Com 20% de veneno, o recall é de 47,4% sem defesa e de 48,5% com defesa.
- **Depois do colapso, a defesa piora o resultado.** A 30% o recall cai de 5,4% (sem defesa) para 0,6% (com defesa). A 40% a sanitização rotula todos os ataques do treino como normais; o modelo aprende uma classe só e nunca alerta.

## Figura 11: resumo final

![Figura 11](11_resumo_final.png)

**O que mostra.** O resumo do trabalho em duas métricas: F1-score (linha de cima) e taxa de falsos negativos (linha de baixo), para a inversão aleatória (coluna da esquerda) e a direcionada (coluna da direita).

**Como ler.** Em cada taxa de envenenamento há duas barras: a cinza é o modelo sem defesa e a verde é o modelo com a sanitização de rótulos. O número acima da barra é o valor em %. No F1, a defesa ajudou onde a barra verde é mais alta que a cinza. Na taxa de falsos negativos, ela ajudou onde a barra verde é mais baixa.

**O que os números indicam.**

- **Inversão aleatória (esquerda):** a defesa perde por pouco até 10% (F1 de 90,4% para 89,2% a 0%) e ganha a partir de 20%, com folga a 40%: o F1 sobe de 71,1% para 83,0% e os falsos negativos caem de 28,5% para 17,7%.
- **Inversão direcionada (direita):** as barras cinza e verde têm quase a mesma altura até 20%, e o F1 cai de cerca de 90% para cerca de 64% com ou sem defesa. A 30% ele é de 10,3% sem defesa e de 1,2% com defesa.
