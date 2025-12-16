# Discretization

## Conceito

Discretização é o processo de transformar dados, funções ou variáveis contínuas (que podem assumir qualquer valor em um intervalo) em valores ou categorias discretas (separadas e contáveis, como números inteiros ou faixas), dividindo o contínuo em partes menores e mais simples para análise, modelagem ou solução computacional, como em árvores de decisão ou equações diferenciais

## Em CG

Como podemos descrever a superfície de um objeto?

É uma das primeiras etapas 
### O que é a superfície de um objeto?

Podemos descrever um objeto como uma nuvem de pontos, esses pontos que podem ser capturados com algumas técnicas como o laser para calculo de distancia. Cada ponto é um vértice.

==Quanto mais pontos = Mais resolução==

Existem buracos entre os pontos! Podemos tapar esses buracos com mais pontos!

![[Pasted image 20251215201754.png]]
## Por que estamos discretizando?

Justamente por que estamos passando para o digital, porque o conteúdo que será utilizado no render é algo que é contínuo na vida real, e o mundo digital é discreto.

## Formas de discretização

Podemos discretizar funções, como a exponencial, que ao invés de mostrar o gráfico inteiro podemos mostrar **amostras** dessa função.

Se quisermos descrever uma curva?

Podemos usar a Curva de Bézier Cúbica para fazer a criação da curva com pontos de controle.

### Níveis de continuidade:


### Vídeo das Splines:

---

## 📌 Resumo do Vídeo sobre Splines e Continuidade

Este vídeo apresenta uma exploração aprofundada de **splines**, com foco principal em **splines cúbicas uniformes**, abordando seus fundamentos matemáticos, interpretações geométricas, aplicações práticas e o conceito crucial de **continuidade** em curvas. O apresentador compartilha uma jornada de pesquisa de mais de um ano sobre como definir caminhos suaves, revelando complexidades e nuances muito além das expectativas iniciais.

---

## 🔹 Conceitos Centrais e Definições

- **Caminho e Suavidade**: O vídeo começa questionando o que define um “caminho suave”, mostrando que caminhos em jogos, animações, gráficos vetoriais e até fontes de navegadores são todos baseados em splines.
    
- **Spline**: Uma ferramenta matemática que gera curvas a partir de pontos de controle, respeitando propriedades específicas de continuidade e forma.
    
- **Curvas de Bézier**: Blocos fundamentais das splines, criadas por interpolação linear recursiva (_lerp_). As curvas de Bézier existem em diferentes graus:
    
    - **Linear (2 pontos)**
        
    - **Quadrática (3 pontos)**
        
    - **Cúbica (4 pontos)** — a mais comum, amplamente utilizada em fontes e gráficos vetoriais.
        

---

## 🔹 Representações Matemáticas das Curvas de Bézier

|Representação|Descrição|Propriedade-chave|
|---|---|---|
|**Algoritmo de DeCasteljau**|Interpolação linear recursiva entre pontos para gerar a curva|Numericamente estável, conceitualmente simples|
|**Polinômios de Bernstein**|Expressa a curva como somas ponderadas dos pontos de controle|Combinação convexa, pesos somam 1|
|**Forma Polinomial**|Fatoração das funções base em potências do parâmetro (t) (t, t², t³)|Computacionalmente eficiente|
|**Forma Matricial**|Encapsula a matemática da curva em uma matriz característica|Útil para otimização e reconhecimento de padrões|

---

## 🔹 Desafios das Curvas de Bézier de Grau Elevado

- Curvas de Bézier de grau alto (ex.: dodecicas) **não possuem controle local**: mover um ponto de controle afeta toda a curva.
    
- Elas **não passam pela maioria dos pontos de controle**, dificultando o design preciso.
    
- Tornam-se **computacionalmente caras** e **numericamente instáveis**.
    

---

## 🔹 Splines de Bézier: Conectando Múltiplas Curvas Cúbicas

- Ao unir várias curvas cúbicas de Bézier em pontos compartilhados (nós), recupera-se o **controle local**.
    
- O espaço do parâmetro se estende além de ([0,1]), usando um parâmetro global (u).
    
- Cada ponto de controle influencia apenas um trecho local da curva.
    
- A spline cúbica de Bézier passa por **cada terceiro ponto de controle**, facilitando o desenho da forma.
    
- Ideal para estruturas complexas como estradas e montanhas-russas.
    

---

## 🔹 Configurações de Tangente nas Junções

|Configuração de Tangente|Descrição|Continuidade / Efeito|
|---|---|---|
|**Tangentes Separadas**|Tangentes quebradas, criando cantos vivos|C⁰ contínua|
|**Tangentes Alinhadas**|Tangentes alinhadas, mas não espelhadas|G¹ contínua (tangente contínua)|
|**Tangentes Espelhadas**|Tangentes alinhadas e espelhadas no nó|C¹ contínua (posição e velocidade)|

---

## 🔹 Tipos de Continuidade Explicados

|Tipo de Continuidade|Descrição|Requisitos Matemáticos|Aplicação / Importância|
|---|---|---|---|
|**C⁰ (Posicional)**|Curvas se conectam sem saltos|Segmentos se encontram no mesmo ponto|Conexão básica, sem lacunas|
|**C¹ (Velocidade)**|Primeira derivada contínua|Vetores tangentes iguais em direção e magnitude|Transições suaves de velocidade|
|**C² (Aceleração)**|Segunda derivada contínua|Vetores de aceleração coincidem|Curvatura suave, essencial em animações|
|**Gⁿ (Geométrica)**|Continuidade ignorando parametrização|Continuidade de tangente ou curvatura até ordem n|Design onde a forma importa mais que a velocidade|

- **Continuidade paramétrica (Cⁿ)** exige que as derivadas coincidam exatamente.
    
- **Continuidade geométrica (Gⁿ)** permite reparametrização, focando na forma.
    
- Exemplo: **G¹** mantém a direção da tangente, mas permite mudanças bruscas de velocidade.
    

---

## 🔹 Insights Avançados sobre Continuidade

- **C² com Bézier cúbicas** não é possível sem perder controle local.
    
- **C³** leva à perda total de controle e extrema sensibilidade.
    
- **G²**, essencial no design industrial (ex.: carrocerias), garante reflexos suaves e ausência de emendas visuais.
    
- O **pente de curvatura (curvature comb)** é uma ferramenta visual para analisar variações de curvatura.
    

---

## 🔹 Outros Tipos de Splines Abordados

|Tipo de Spline|Características|Continuidade|Casos de Uso / Observações|
|---|---|---|---|
|**Spline de Hermite**|Definida por pontos finais e velocidades explícitas|C¹ contínua|Animação, controle direto de velocidade|
|**Spline Linear**|Segmentos de reta entre pontos|C⁰ contínua|Simples, barata, passa por todos os pontos|
|**Spline Cardinal**|Velocidades calculadas automaticamente|C¹ contínua|Ajuste de rigidez; pode se aproximar da linear|
|**Catmull-Rom**|Spline cardinal com escala ½; passa pelos pontos|C¹ contínua, G¹|Muito usada em jogos|
|**B-Spline**|Não interpolante, extremamente suave|C² contínua, G²|Design industrial, superfícies suaves|

---

## 🔹 Principais Conclusões sobre Continuidade e Escolha de Splines

- **C⁰**: garante conexão sem lacunas.
    
- **C¹**: evita mudanças abruptas de velocidade.
    
- **C²**: garante curvatura suave, crucial para animações e design visual.
    
- **G¹ / G²**: focam na suavidade da forma, não da velocidade.
    
- Cada spline equilibra **controle local**, **suavidade** e **custo computacional**.
    
- **Splines de Bézier** oferecem ótimo controle e cantos definidos.
    
- **Splines de Hermite** são ideais para animação.
    
- **Catmull-Rom** fornece suavidade automática passando pelos pontos.
    
- **B-splines** oferecem a melhor suavidade (C²), sacrificando interpolação.
    

---

## 🔹 Considerações Finais do Criador

- O vídeo levou mais de um ano para ser produzido.
    
- O criador pretende explorar **splines não uniformes** e **NURBS** futuramente.
    
- Houve uma tentativa de criar uma spline interpolante com C², mas os resultados visuais foram ruins.
    
- O processo envolveu desafios pessoais, incluindo burnout.
    
- A principal conclusão é que **splines são geradores de curvas**, não apenas curvas, e que a forma como elas se conectam é fundamental.
    

---

## 📘 Glossário de Termos Importantes

|Termo|Definição|
|---|---|
|**Lerp**|Interpolação linear entre dois pontos|
|**Pontos de Controle**|Pontos que definem a forma da spline|
|**Nós / Junções**|Pontos onde segmentos da spline se conectam|
|**Espaço de Parâmetros**|Domínio do parâmetro que percorre a curva|
|**Continuidade (Cⁿ)**|Critério de suavidade baseado em derivadas|
|**Continuidade Geométrica (Gⁿ)**|Suavidade da forma, ignorando parametrização|
|**Pente de Curvatura**|Visualização da magnitude da curvatura ao longo da curva|
|**Círculo Osculador**|Círculo que melhor aproxima a curvatura em um ponto|

---

## 📊 Tabela-Resumo dos Tipos de Continuidade

|Continuidade|Significado|Condição Matemática|Nome Comum|Importância|
|---|---|---|---|---|
|C⁰ / G⁰|Continuidade de posição|Curvas se encontram nos nós|Posicional|Conexão básica|
|C¹|Primeira derivada contínua|Velocidade contínua|Continuidade de velocidade|Movimento suave|
|G¹|Direção da tangente contínua|Tangentes alinhadas|Continuidade de tangente|Forma suave|
|C²|Segunda derivada contínua|Aceleração contínua|Continuidade de curvatura|Essencial em animação|
|G²|Curvatura contínua|Curvatura contínua|Continuidade geométrica|Design industrial|
|C³ / G³|Terceira derivada contínua|Variação suave da curvatura|Continuidade de “jolt”|Pouco usada|

---

## 🧾 Conclusão

Este vídeo oferece uma visão profunda e matematicamente rigorosa sobre **splines**, com ênfase especial nas **classes de continuidade e suas implicações geométricas**. Ele destaca os compromissos entre suavidade, controle local e eficiência computacional, trazendo insights práticos para desenvolvimento de jogos, gráficos vetoriais, animação e design industrial.

---

**Fim da Tradução** ✅

Se quiser, posso **resumir ainda mais**, **adaptar para estudo** ou **transformar em material de aula/anotações**.
