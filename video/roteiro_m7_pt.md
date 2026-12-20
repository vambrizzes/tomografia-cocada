# M7 — Roteiro de apresentação e gravação

**Projeto:** Tomografia algébrica — trabalho final de CoCADa (UFRJ)  
**Duração planejada:** 19 minutos  
**Idioma:** português  
**Slides:** `slides_m7_pt.pptx` (17 slides)  
**Repositório:** <https://github.com/v-ambrizzi/tomografia-cocada>

Este roteiro acompanha a sequência dos slides. Os tempos são metas de fala, não pausas obrigatórias. As deduções foram mantidas no nível do Caderno CoCADa; os resultados numéricos vêm dos relatórios EXP1–EXP7 versionados no repositório.

## Mapa de tempo

| Slide | Tempo | Conteúdo |
|---:|---:|---|
| 1 | 00:30 | Título e tese |
| 2 | 01:00 | Pergunta central |
| 3 | 01:00 | Modelo \(Ax=b\) |
| 4 | 01:00 | Exercício E5: matriz e medições |
| 5 | 01:30 | Posto, núcleo e ambiguidade |
| 6 | 01:00 | Phantom 5×5 e direções |
| 7 | 01:00 | Shepp–Logan 64×64 |
| 8 | 01:00 | Critério de norma mínima |
| 9 | 01:30 | Dedução por QR |
| 10 | 01:00 | Implementação do QR |
| 11 | 02:00 | EXP4: reconstrução 5×5 |
| 12 | 01:30 | EXP5: ruído e mínimos quadrados |
| 13 | 01:10 | Gradiente descendente |
| 14 | 01:10 | Autovalores e convergência |
| 15 | 01:10 | Gauss–Seidel e Kaczmarz |
| 16 | 01:00 | Conclusões e limites |
| 17 | 00:30 | Referências |
| **Total** | **19:00** | |

---

## Texto para apresentação

### Slide 1 — Tomografia algébrica (00:30)

Neste trabalho, vou estudar a reconstrução de imagens a partir de projeções usando sistemas lineares. A pergunta que guia a apresentação é: quando as medições não determinam todos os pixels, o que a matemática permite concluir sobre a imagem reconstruída? Para responder, vou conectar o modelo de tomografia a conteúdos de CoCADa: posto e núcleo, solução de norma mínima por QR, mínimos quadrados e métodos iterativos.

### Slide 2 — A pergunta central (01:00)

Uma imagem pode ser entendida como um conjunto de valores desconhecidos. Em vez de observar cada pixel diretamente, o modelo considera medições feitas por raios que atravessam a imagem. Cada raio informa uma soma de valores. O objetivo é usar essas somas para estudar a imagem que poderia tê-las produzido.

O ponto importante é que obter uma imagem numericamente não significa necessariamente identificar a imagem verdadeira. Quando o sistema tem mais incógnitas independentes do que medições independentes, diferentes imagens podem produzir exatamente os mesmos dados. Portanto, o trabalho não pergunta apenas qual algoritmo calcula uma imagem, mas o que é identificável, qual critério permite escolher uma solução e quais limitações permanecem mesmo depois do cálculo.

A sequência será: formular as medições como um sistema linear, analisar o exemplo pequeno do Exercício E5, ampliar para grades 5×5 e 64×64 e, por fim, comparar métodos diretos e iterativos.

### Slide 3 — Da imagem ao sistema linear (01:00)

Representamos o corte da imagem por uma grade de \(N\) por \(N\) pixels. Cada pixel corresponde a uma incógnita, reunida no vetor \(x\), com \(N^2\) componentes. As medições dos raios formam o vetor \(b\).

A matriz \(A\) descreve quais pixels participam de cada medição. No modelo didático usado no material da disciplina, a entrada \(A_{ij}\) vale um quando o pixel \(j\) pertence ao raio \(i\), e zero quando não pertence. Assim, cada componente de \(b\) é uma soma das densidades atravessadas pelo raio, e todas as medições podem ser escritas em conjunto como \(Ax=b\).

A matriz é esparsa nos casos maiores: cada raio atravessa uma parcela pequena do total de pixels. A construção do projeto usa retas discretas identificadas por aritmética inteira. Isso evita ambiguidades de arredondamento, mas também deixa claro que estamos diante de um modelo algébrico simplificado, não de uma simulação física completa de um tomógrafo.

### Slide 4 — Exercício E5: grade 2×2 (01:00)

O primeiro caso é o Exercício E5 do livro de Pereira e Paixão. A grade tem quatro pixels, organizados em duas linhas e duas colunas. Os feixes horizontais medem \(x_1+x_2\) e \(x_3+x_4\). Os verticais medem \(x_1+x_3\) e \(x_2+x_4\).

Ordenando as equações como horizontal superior, horizontal inferior, vertical esquerda e vertical direita, obtemos a matriz apresentada no slide. Para a imagem de referência \(x=(2,3,2,5)\), as medições são \(b=(5,7,4,8)\).

O caso é pequeno o suficiente para examinar a estrutura do sistema sem esconder o raciocínio em código. Apesar de termos quatro equações e quatro incógnitas, isso não garante que as quatro equações sejam independentes. O determinante da matriz é zero, e essa dependência é justamente o que leva ao núcleo não trivial.

### Slide 5 — Posto e núcleo (01:30)

O posto da matriz é três, e seu núcleo tem dimensão um. Um vetor que gera esse núcleo é \(n=(1,-1,-1,1)\). Isso significa que, se somarmos qualquer múltiplo de \(n\) a uma solução, as medições permanecem inalteradas: \(A(x+tn)=Ax\), porque \(An=0\).

A família completa de soluções pode ser escrita como \(x=x_{min}+tn\), em que \(t\) é qualquer número real. Para os dados do exercício, a solução de norma mínima é \((1,5; 3,5; 2,5; 4,5)\). Mas a imagem de referência \((2,3,2,5)\) também pertence à família e produz exatamente o mesmo vetor \(b\).

A dependência entre as medições pode ser interpretada fisicamente: a soma das duas medidas horizontais precisa ser igual à soma das duas medidas verticais, porque ambas representam a massa total da grade. Um quinto raio diagonal, que mede \(x_1+x_4\), separa as duas imagens: para a imagem verdadeira o resultado é sete; para a solução de norma mínima, é seis. Esse raio adicional elimina a ambiguidade neste exemplo.

### Slide 6 — Do caderno à grade 5×5 (01:00)

O Caderno CoCADa traz um phantom binário 5×5, que foi transcrito diretamente para uma matriz de zeros e uns no projeto. A partir dele, podemos avaliar como a quantidade de direções afeta a informação disponível.

Com quatro direções, caso chamado \(k=1\), a matriz tem dimensão 28 por 25, posto 21 e nulidade quatro. Portanto, ainda existem quatro graus de liberdade invisíveis às medições. Ao ampliar para oito direções, caso \(k=2\), a matriz passa a 80 por 25 e tem posto-coluna completo 25. Nesse cenário, a solução exata, quando consistente, é única.

Esse resultado é uma comparação algébrica: adicionar direções pode eliminar o núcleo. Mas é importante separar duas ideias. Ter posto completo significa unicidade no modelo exato; não significa, por si só, que a reconstrução seja pouco sensível a ruído ou a erros de medição.

### Slide 7 — Grade 64×64 (01:00)

Para examinar uma imagem maior, o projeto usa o phantom Shepp–Logan redimensionado para 64×64 pixels. Agora temos 4096 incógnitas, e a matriz é construída diretamente em formato esparso.

Com \(k=3\), são 16 direções e 3410 medições. A referência numérica de posto é 2727, com nulidade 1369. Com \(k=5\), são 40 direções e 13.898 medições. Nesse caso, o limite inferior calculado sobre o corpo finito \(GF(2)\) já alcança 4096; isso certifica posto-coluna completo sobre os reais, pois existe um menor de ordem 4096 com determinante ímpar e, portanto, não nulo.

A comparação também mostra que o condicionamento importa. O caso \(k=3\) tem número de condição positivo de aproximadamente \(5,9\times10^6\), enquanto o caso \(k=5\) fica em torno de \(3,9\times10^3\). Logo, a aquisição completa elimina o núcleo e, neste conjunto, melhora também o condicionamento; posto completo e estabilidade, porém, continuam sendo conceitos distintos.

### Slide 8 — Critério de norma mínima (01:00)

Quando o sistema é consistente, mas tem infinitas soluções, precisamos de um critério para selecionar uma delas. O Caderno CoCADa apresenta a solução de norma mínima: escolher, entre todos os vetores que satisfazem \(Ax=b\), aquele que minimiza \(\|x\|_2^2\).

Esse critério favorece uma solução de menor energia euclidiana. Geometricamente, ela é a solução ortogonal ao núcleo. O critério é matematicamente bem definido e produz um único vetor, mas não é uma afirmação sobre a imagem física verdadeira. O exemplo 2×2 já mostrou que a imagem verdadeira pode diferir da solução de norma mínima por um vetor que pertence ao núcleo.

Além disso, o critério não impõe que os pixels sejam não negativos. Isso aparece no EXP4, em que a solução calculada tem algumas entradas negativas. Essa é uma limitação do problema de otimização que foi escolhido, e não um erro de aritmética.

### Slide 9 — Dedução por QR (01:30)

Para obter a solução de norma mínima, considere uma matriz larga e um subconjunto de linhas linearmente independentes, representado por \(A_{ind}\). Fatoramos a transposta como \(A_{ind}^T=QR\), em que as colunas de \(Q\) são ortonormais e \(R\) é triangular superior.

Como \(A_{ind}=R^TQ^T\), a equação \(A_{ind}x=b_{ind}\) equivale a \(R^TQ^Tx=b_{ind}\). Definimos \(v=Q^Tx\) e resolvemos o sistema triangular \(R^Tv=b_{ind}\) por substituição direta. Assim, qualquer vetor solução precisa ter a componente \(Qv\) nessa direção.

Agora, podemos escrever uma solução geral como \(x=Qv+z\), em que \(z\) é ortogonal às colunas de \(Q\). Pela ortonormalidade, o quadrado da norma é a soma \(\|v\|_2^2+\|z\|_2^2\). O valor mínimo ocorre quando \(z=0\). Portanto, a solução procurada é \(x_{min}=Qv=Q(R^T)^{-1}b_{ind}\), com a inversa entendida como uma resolução triangular, não como a formação explícita de uma matriz inversa.

A hipótese sobre as linhas independentes importa: o Gram–Schmidt clássico não pode tratar vetores dependentes como se fossem uma base. Por isso, o projeto seleciona linhas independentes no caso exato e consistente.

### Slide 10 — Implementação do QR (01:00)

No código, a seleção de linhas independentes é feita com Gram–Schmidt modificado. O projeto inclui uma segunda passagem de ortogonalização para melhorar a estabilidade numérica. Em seguida, fatoramos a transposta das linhas selecionadas e resolvemos o sistema triangular. Por fim, conferimos o resíduo no sistema original para detectar inconsistências.

Isso representa o princípio de implementação adotado no trabalho: construir no próprio projeto os algoritmos centrais que estão sendo estudados, enquanto NumPy e SciPy fornecem operações vetoriais e esparsas e as rotinas numéricas prontas são usadas como oráculos nos testes.

O QR próprio é destinado aos casos pequenos previstos, como as grades 2×2 e 5×5. Para a grade 64×64, não usamos o QR denso próprio como solução geral: a dimensão e a esparsidade motivam os métodos iterativos que veremos a seguir.

### Slide 11 — EXP4: reconstrução do phantom 5×5 (02:00)

Este slide apresenta o resultado do EXP4. À esquerda está o phantom verdadeiro do caderno. No centro está a reconstrução por norma mínima obtida usando apenas as direções \(k=1\). À direita está a diferença entre o phantom verdadeiro e a solução calculada.

As duas imagens centrais não são iguais, mas as medições coincidem dentro da precisão numérica. O relatório registra um resíduo \(\|Ax_{min}-b\|_2\) de aproximadamente \(7,56\times10^{-15}\). Também registra \(\|A(x_{true}-x_{min})\|_2\) de aproximadamente \(7,64\times10^{-15}\). Ou seja, a diferença entre as imagens está no núcleo e, por isso, não é detectada pelos raios usados.

A norma euclidiana da imagem verdadeira é aproximadamente 2,6458, e a da solução de norma mínima é aproximadamente 2,6077. Isso confirma que o critério realmente escolheu a solução de menor norma entre as soluções consistentes consideradas.

É importante interpretar a figura corretamente. A solução não é uma fotografia mais suave nem uma estimativa clínica. É o vetor que minimiza a norma sob a restrição das medições. Algumas entradas são negativas e outras ultrapassam um, embora o phantom original seja binário. Isso evidencia o que o modelo não impõe: não negatividade nem limites físicos para as densidades. O resultado serve para visualizar a liberdade matemática que as medições deixam.

### Slide 12 — EXP5: ruído e mínimos quadrados (01:30)

Até aqui, consideramos sistemas exatos e consistentes. No EXP5, perturbamos o vetor de medições. A perturbação é construída como \(\varepsilon=\rho\|b\|_2 z/\|z\|_2\), em que \(z\) é uma realização gaussiana e \(\rho\) controla a norma total do ruído em relação à norma das medições. A semente usada é 20261216.

O experimento usa o phantom 5×5 com \(k=2\), cuja matriz tem dimensão 80 por 25 e posto-coluna completo. A mesma medição perturbada é entregue ao gradiente descendente e ao QR de mínimos quadrados em cada nível de ruído. Assim, a comparação não mistura diferenças entre algoritmos com diferenças entre amostras de ruído.

Para zero por cento, o erro relativo da imagem fica próximo de zero. Em um por cento, ele é aproximadamente 0,925 por cento; em cinco por cento, aproximadamente 4,624 por cento. O resíduo de mínimos quadrados também aumenta. Mas ele não é o mesmo que o erro relativo da imagem: parte do ruído pode ser absorvida pela solução, enquanto o restante aparece no resíduo das medições.

### Slide 13 — Gradiente descendente (01:10)

O gradiente descendente resolve o problema de mínimos quadrados minimizando a função \(E(x)=\frac12\|Ax-b\|_2^2\). Seu gradiente é \(A^T(Ax-b)\). Portanto, a atualização é \(x^{k+1}=x^k-\alpha A^T(Ax^k-b)\), ou, equivalentemente, uma iteração afim com matriz \(I-\alpha A^TA\).

Essa forma permite conectar o método ao conteúdo de sistemas iterativos e autovalores. A rotina implementada usa produtos matriz-vetor e aceita matrizes densas e esparsas, sem precisar materializar \(A^TA\) como uma matriz densa.

Há ainda uma conexão importante com a norma mínima. Quando começamos em \(x^0=0\), a componente inicial no núcleo é nula. Como o gradiente está no espaço das linhas de \(A\), essa componente não é criada durante as iterações. Assim, no caso estudado, o limite é a solução de mínimos quadrados de norma mínima.

### Slide 14 — Autovalores e convergência (01:10)

No Exercício E5, os autovalores de \(A^TA\) são, numericamente, zero, dois, dois e quatro. Para os autovalores positivos, a condição de convergência é \(0<\alpha<2/\lambda_{max}\). Como o maior autovalor é quatro, o limite superior é 0,5.

Com \(\alpha=0,4\), os fatores \(1-\alpha\lambda_i\) correspondentes aos autovalores positivos têm módulo máximo 0,6. O experimento converge em 55 iterações, de acordo com essa previsão. Já com \(\alpha=0,6\), o fator associado ao autovalor quatro é \(-1,4\), cujo módulo é maior que um. A iteração diverge; após 30 passos, o erro fica em torno de \(1,45\times10^5\).

O autovalor zero merece atenção: ele produz fator um nas direções do núcleo. Não há contração nessas direções. Começar em zero é o que faz o componente do núcleo permanecer nulo e permite convergir para a solução de norma mínima.

### Slide 15 — Gauss–Seidel e Kaczmarz (01:10)

O último método compara Gauss–Seidel aplicado ao sistema \(AA^Ty=b\), com \(x=A^Ty\), e as projeções cíclicas de Kaczmarz. Escrevendo a linha \(i\) de \(A\) como \(a_i^T\), a atualização da coordenada correspondente em Gauss–Seidel induz uma variação \(\delta_i=(b_i-a_i^Tx)/\|a_i\|_2^2\). Ao atualizar \(x=A^Ty\), obtemos \(x_{novo}=x+\delta_i a_i\), exatamente a projeção de Kaczmarz sobre a equação \(a_i^Tx=b_i\).

No EXP7, para o phantom 5×5 com \(k=1\), Gauss–Seidel e Kaczmarz convergem em 24 varreduras e suas soluções diferem por aproximadamente \(6,35\times10^{-16}\). O gradiente descendente precisa de 1678 iterações, e o QR fornece a referência direta em uma resolução.

A equivalência e a comparação são restritas ao sistema exato e consistente definido no experimento. Não estamos afirmando uma garantia geral de convergência para toda matriz semidefinida ou para os dados ruidosos do EXP5. Os tempos de execução variam com a máquina e não devem ser apresentados como benchmark universal.

### Slide 16 — Conclusões e limites (01:00)

A conclusão principal é que posto e núcleo descrevem o quanto as medições identificam a imagem. Quando existe núcleo, há mudanças nos pixels que não alteram nenhum raio. A solução de norma mínima fornece uma escolha única, calculável por QR, mas não recupera por si só a parte invisível.

Quando as medições são ruidosas e o sistema fica inconsistente, o objetivo passa a ser mínimos quadrados. O gradiente descendente oferece um método iterativo cuja convergência pode ser prevista pelos autovalores. Gauss–Seidel em \(AA^T\) e Kaczmarz têm atualizações equivalentes no caso exato e consistente estudado.

O escopo também tem limites claros: retas discretas e pesos zero ou um não representam toda a física de raios X; não impomos não negatividade nem regularização; não implementamos retroprojeção filtrada. Portanto, este é um estudo acadêmico da formulação algébrica, não uma ferramenta de diagnóstico nem uma reconstrução clínica.

### Slide 17 — Referências (00:30)

A base curricular vem do livro de Pereira e Paixão, especialmente a seção de tomografia e o Exercício E5; do Caderno CoCADa, que apresenta o phantom 5×5 e a dedução da norma mínima; e da Apostila de Teixeira, no capítulo de métodos iterativos. As referências complementares situam a tomografia algébrica, os métodos ART e Kaczmarz e o phantom Shepp–Logan. O repositório público reúne o código, os resultados reproduzíveis, as deduções completas, a licença e as referências. Obrigado.

---

## Recomendações de gravação e revisão

1. Grave a apresentação em 16:9, usando os slides em tela cheia e mantendo a fala em português. OBS Studio ou o gravador nativo do Windows podem capturar tela e voz.
2. Faça uma passagem de leitura com cronômetro. O objetivo é ficar próximo de 19 minutos; não acelere as deduções de QR e de convergência para compensar pausas.
3. Na edição, remova apenas erros claros, pausas longas e trechos de preparação. Evite transições e efeitos que consumam tempo sem explicar conteúdo.
4. Antes de publicar, confira se as equações e os números estão legíveis no vídeo exportado, se o áudio está inteligível e se o arquivo/link abre sem autenticação inesperada.
5. A entrega prevista no contexto do projeto é pelo Google Classroom. Caso use link, confirme que o professor tem permissão para visualizar. O prazo original registrado no contexto era 23h59 de 16 dez. 2026 e já passou; a situação efetiva de aceitação/entrega deve ser confirmada diretamente no Classroom.

## Conferência factual do roteiro

- Os números do E5 e do EXP1 vêm de `results/exp1_e5.txt`.
- O phantom 5×5 e os resultados de projeção vêm de `results/m2_phantom_5x5.txt`.
- Os dados de 64×64 vêm de `results/exp2_axis_projections.txt` e `results/exp3_rank_table.txt`.
- A matriz da reconstrução de norma mínima e os resíduos do EXP4 vêm de `results/exp4_minimum_norm_5x5.txt`.
- A tabela de ruído vem de `results/exp5_noise_robustness.txt`.
- Os autovalores e os testes de passo vêm de `results/exp6_gradient_descent_e5.txt`.
- A comparação de métodos vem de `results/exp7_method_comparison_5x5.txt`.
