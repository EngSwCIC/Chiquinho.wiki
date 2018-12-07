# Grupo 04

Nós refatoramos e documentamos todos os métodos relacionados às features feitas nas sprints 06 e 07 por esse grupo (#60, #61, #62, #71, #72, #73, #88, #89), de forma que todos os métodos estavam dentro das especificações de documentação, porcentagem de cobertura de testes, pontuação ABC e complexidade ciclomática. Além disso, nós documentamos minimamente os demais métodos e classes presentes no projeto e implementamos a feature #74 com seus testes.

## Rdoc

Documentamos o projeto utilizando a gem 'Rdoc'. Por meio de comentários no projeto, podemos rodar o comando `rdoc app/` na raiz do diretório de projeto e obter na pasta doc a documentação de todo o projeto. A documentação engloba todas os métodos, classes e módulos do projeto. Abaixo, temos um exemplo de página de documentação gerada pelo Rdoc.

![](https://i.imgur.com/eFWKAh9.jpg)

## Pontuação ABC

A análise da pontuação ABC dos métodos do projeto foi feita por meio das gems 'metric_fu' e 'flog'. Nessa sprint nós garantimos que os métodos _implementados por esse grupo_ tinham uma pontuação ABC menor que 20. Abaixo, temos a lista dos métodos com as maiores pontuações ABC. 

![](https://i.imgur.com/edTXTNx.jpg)

## Complexidade ciclomática

A análise da complexidade ciclomática dos métodos do projeto foi feita por meio das gems 'metric_fu' e 'saikuro'. Nessa sprint nós garantimos que os métodos _implementados por esse grupo_ tinham uma complexidade ciclomática menor que 10. Abaixo, temos a lista dos métodos com as maiores complexidades ciclomáticas. 

![](https://i.imgur.com/bpbinZd.jpg)

## Cobertura de testes

A análise da cobertura dos testes foi feita por meio da gem 'simplecov'. Nessa sprint, nós garantimos que os arquivos de teste relativos às features _implementadas por esse grupo_ possuíam uma cobertura maior que 90% dos arquivos. Abaixo, temos a cobertura de alguns métodos gerada pela gem 'simplecov'.

![](https://i.imgur.com/KMwobGm.jpg)



--------------
# Grupo 07

Na Sprint 8 realizamos o refatoramento das features desenvolvidas nas sprints 6 e 7

Utilizamos as ferramentas Flog e Saikuro para obter o ABC score e a Complexidade Ciclomática, respectivamente, e procuramos minimzar estas duas estatísticas o máximo possível.

Features refatoradas: #78 #79 #80 #81 #82 #83 #84 #85

Adicionalmente fizemos a documentação do código com a ferramenta RDoc.

E com o SimpleCov determinamos a porcentagem do código coberto.

Lembrando que o código das features que implementamos se limita à controladora **Topics** e suas respectivas Views, Model e Helpers

## RDoc

Utilizamos a gema RDoc para gerar a documentação das features implementadas. Procuramos manter os comentários concisos e úteis.

![](https://i.imgur.com/1m4L936.png)

## Pontuação ABC

Fizemos o cálculo do ABC score com as gemas metric_fu e flog. Inicialmente tivemos alguns problemas em reduzir esta estatística, mas após refatorar o código mais uma vez tivemos êxito em reduzi-la significativamente. Anteriormente haviam funções no código com ABC score maior ou igual a 20, mas após a segunda refatoração terminamos com uma média de 6.8/função, com o maior ABC score sendo 10.1

![](https://i.imgur.com/cIo5ZTa.png)

## Complexidade ciclomática

Fizemos o cálculo da Complexidade Ciclomática com as gemas metric_fu e flog. Na primeira refatoração já tinhamos uma complexidade ciclomática menor ou igual a 5, por função, mas conseguimos reduzi-la ainda mais, resultando em uma complexidade ciclomática máxima igual a 2 dentre as funções analisadas. Tentamos reduzir ainda mais a complexidade total do módulo, entretanto isso envolveria reduzir o número de funções do módulo. Para isso teríamos que utilizar variáveis de instância do objeto da controladora fora da mesma, o que caracterizaria uma quebra de arquitetura e obfuscaria a utilidade das mesmas. Todas as funções menos intrínsecas possíveis da classe foram delegadas ao modulo helper da mesma.

![](https://i.imgur.com/p7yOmyD.png)

## Cobertura de testes

Através da gema simplecov calculamos a porcentagem da cobertura de testes realizadas pelo grupo, e garantimos que a mesma seria maior do que 90% **para as features implementadas**.

![](https://i.imgur.com/47WVYeH.png)