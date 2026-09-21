# Football Analytics: Eficiência de Finalização e Criação (xG & xA)

## Visão Geral do Projeto
Este projeto tem como objetivo avaliar a verdadeira eficiência de jogadores de futebol em duas frentes principais: **Finalização (Goalscoring)** e **Criação de Jogadas (Playmaking)**. 

Para ir além das estatísticas básicas, o projeto cruza os gols e assistências reais com as métricas de **Expected Goals (xG)** e **Expected Assists (xA)**, revelando quem são os *overperformers* (jogadores que entregam mais do que a qualidade da chance sugere) e os *underperformers* (jogadores com baixa taxa de conversão).

## O Desafio: O Viés de Minutagem
Analisar o volume absoluto de gols ou assistências frequentemente beneficia jogadores que simplesmente acumularam mais minutos em campo, mascarando a eficiência real de atletas que jogaram menos, mas foram mais letais ou criativos.

**A Solução Analítica:**
Para corrigir esse viés, todo o pipeline de dados foi desenvolvido aplicando a normalização **P90 (por 90 minutos)**. As métricas foram recalibradas para refletir a produtividade média de cada atleta por partida completa, e um filtro de minutagem (mínimo de 900 minutos, equivalente a 10 partidas completas) foi aplicado para reduzir o ruído de amostras muito pequenas — reduzir, não eliminar (ver Limitações Metodológicas).

## Metodologia e Métricas Analisadas

* **Gols P90 vs xG P90:** Avalia a capacidade de finalização do atleta ponderada pelo tempo de jogo.
* **Assists P90 vs xA P90:** Mede a qualidade do passe final e a dependência da conversão dos companheiros de equipe.
* **Eficiência (Saldo P90):** A diferença entre o real e o esperado, ambos normalizados por 90 minutos (`Gols P90 − xG P90` e `Assists P90 − xA P90`). Um saldo positivo indica um *Overperformer*.

## Limitações Metodológicas Conhecidas

**1. Nenhum saldo observado é estatisticamente distinguível de acaso.**
Sob a hipótese de que um jogador converte exatamente na taxa esperada, gols segue aproximadamente uma distribuição de Poisson com média xG, e o desvio-padrão do saldo é da ordem de raiz de xG. Aplicando esse teste à amostra, apenas 2 dos 295 jogadores ultrapassam dois desvios em qualquer direção, quando o acaso sozinho produziria cerca de 13. Mais que isso: o desvio-padrão dos escores z é 0,76, abaixo do 1,0 que puro ruído geraria. A dispersão observada dos saldos não é apenas compatível com variância aleatória, é mais estreita que ela. Esta análise mede o que aconteceu, não habilidade de finalização.

**2. Não há filtro de posição.**
Dos 295 jogadores acima de 900 minutos, 165 têm xG por 90 abaixo de 0,10 — zagueiros, volantes e goleiros. Comparar a conversão de um centroavante com a de um zagueiro que marcou de bola parada não responde à mesma pergunta. A população adequada para analisar finalização são jogadores com volume relevante de chutes.

**3. Os dados são de temporada parcial.**
A base cobre 31 rodadas, não um campeonato completo. Overperformance de xG é conhecidamente sujeita a regressão à média, e parte dos saldos positivos desta tabela tende a se dissolver até o fim da temporada.

**4. O saldo A − xA mede principalmente a finalização dos companheiros.**
xA quantifica a qualidade do passe final; a conversão dele em assistência depende de quem recebe. Um passador com saldo negativo pode simplesmente ter companheiros em má fase de finalização. A métrica é informativa sobre o que ocorreu, não sobre a criatividade isolada do jogador.


