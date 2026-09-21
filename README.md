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


