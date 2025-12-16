# Tecelagem

## Em CG

Se trata de interpolar e fechar os buracos que existem na nuvem de pontos para formar uma malha.

## Como?

Podemos usar linhas e curvas para fazer a interpolação entre os pontos. Para escolher entre curvas e linhas depende do que vamos representar e o que vamos perder.

Para objetos retos -> Interpolação Linear

Para objetos curvos -> Interpolação de Curva (Spline)

### O problema das curvas

As curvas tem um custo computacional muito alto, por isso, a linear é muito mais utilizada.

## Como se organizam-se os vértices?

**MALHAS DE TRIANGULOS!!**

Os vértices vão se organizar em triângulos

### Por que triângulos???

É o polígono mais simples com área e eles podem descrever qualquer polígono, além de ele ser sempre planar.

![[Pasted image 20251215205922.png]]

Para montar o resto do arquivo, teremos que ver a luz e as cores, mas serão nas próximas aulas, por agora só temos a superfícies, ou essa malha de triângulos aqui.

## E as curvas?

Em programas de edição de modelos 3d e gráficos vetoriais.

## LOD e quando aumentar e reduzir a resolução.

Quanto mais detalhes quisermos, aumentamos os samples/resolução.