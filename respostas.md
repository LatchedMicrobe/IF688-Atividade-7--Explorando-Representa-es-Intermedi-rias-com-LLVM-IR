# Respostas para a atividade 7 da disciplina IF688

Rodrigo Pontes de Oliveira Lima - rpol

## Código C e Geração de IR
Como estão representadas as funções soma, multiplica e calcula em IR?
    Todas as funçoes aparecem definidas em um bloco chamado "define" que especifica o valor de saida da funçao, o nome da funçao original (definido depois do "@"), e seus parametros depois da definiçao do nome. Alem disso todas as funçoes sao tratadas divididas em blocos basicos de CFG, na forma de "Static Single Assignment", sempre criando novas variaveis para cada declaraçao necessaria para suas operaçoes 

O que aparece no IR que representa a condição if (valor > 10)?
    A condiçao aparece descrita na instruçao "icmp", no qual o valor passado para a funcao passa por uma comparaçao com o valor 10, sendo o resultado dessa operacao de comparaçao armazenado em outra variavel, usada depois na instruçao de branch para definir o bloco para qual o controle ira. ("%5 = icmp sgt i32 %4, 10; br i1 %5, label %6, label %9")

Como são representadas as chamadas às funções auxiliares em IR?
    As funçoes aparecem depois da keyword "call", seguida pelo tipo de retorno da funçao, nome da funçao (especificado de novo com o "@", como se fosse uma variavel global), e os argumentos da mesma entre parenteses. Ex: "%8 = call i32 @multiplica(i32 noundef %7, i32 noundef 2)"

## Modificação do Código
Como o if (temp % 2 == 0) aparece no IR?
    A instruçao usada foi "%9 = icmp eq i32 %8, 0", seguido de um desvio com resultado baseado nessa operaçao de comparaçao.

Como o operador % (módulo) é representado no LLVM IR?
    O operador foi representado pela instruçao "srem" entre o valor contido em uma variavel (de valor inteiro) e 2. ("%8 = srem i32 %7, 2;
  %9 = icmp eq i32 %8, 0")

Quais são os blocos básicos criados pela nova lógica condicional?
    Nenhum novo bloco foi criado por essa logica condicional, somente novas instruçoes foram adicionadas ao bloco inicial do CFG correspondente `a funçao de calcular. Ja na funçao de divisao, um novo CFG inteiro foi gerado.


## Otimização com opt
Que mudanças ocorreram na função main após a otimização?
    As instruçoes contidas na main foram simplificadas usando a operaçao de "tail call", utilizando o mesmo dataframe da funçao "calcula" que os chama. Ex: " %1 = tail call i32 @calcula(i32 noundef 7)"

Alguma função foi inlined (inserida diretamente)? Como identificar?
    Sim, o exemplo mais notavel se mostra na funçao "calcula", ja que alem de toda a divisao de blocos ter sido resumida por meio de funçoes "built-in", nao temos a chamada das funcoes sendo realizada por meio do "call @funçao", contendo todo o bloco da funçao que seria chamada na propria linha. Ex: "%4 = add nsw i32 %0, 5" ao inves de "%4 = add nsw i32 %0, 5"
Alguma variável intermediária foi eliminada? Por quê?
    Sim, a maioria das variaveis que realizava a transferencia de dados para a memoria, ja que seu valor seria o mesmo das variaveis recebidas como parametros, realizando uma propagaçao de copia.

## Visualizando o Grafo de Fluxo de Controle (CFG)
Quantos blocos básicos você consegue identificar na função calcula?
    4 blocos basicos, ou seja, que começam com um label (ou nao) e terminam com um branch (ou quando acabam as instruçoes).
Quais são os caminhos possíveis a partir da condição if (temp % 2 == 0)?
    O controle pode ir para a label "%10", se verdadeira, realizando a operaçao de multiplicaçao por 4, ou para a label "%13", se falsa, realizando a operaçao de divisao por 2, no final sempre levando a label "%16" em que retorna o resultado.

O fluxo de controle inclui blocos de erro ou casos não triviais (e.g., retorno precoce)?
    Nao, o fluxo de controle so possui as situaçoes possiveis de desvio de controle de execuçao de nossa funçao, nao abarcando erros possiveis ou casos adversos (pois o grafo perderia toda sua capacidade de representaçao se tentasse incluir todas as situaçoes de erro possiveis)

Há blocos com apenas instruções de salto? O que você imagina que isso indica?
    Nao, isso mostra que nao ha desvios inuteis sendo realizados em nosso codigo, pois blocos de desvio puro sem nenhum codigo associado poderia (na maioria das vezes), ser retirados sem problemas para a semantica do codigo, mostrando possiveis otimizaçoes na logica de desvio.

