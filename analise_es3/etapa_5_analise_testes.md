# Etapa 5 - Leitura qualitativa dos testes

## Criterio de escolha da amostra (15 testes)
Selecionamos 15 funcoes/casos de teste representativos de diferentes modulos (	est_lists.py, 	est_number.py e 	est_time.py) para cobrir formatacao de listas, numeros/metricas e datas/horarios, incluindo casos normais, borda e dependencia de tempo/idioma.

## Avaliacao dos 15 testes (o que verifica, qtd de assecoes e FIRST)
1. 	est_natural_list (	ests/test_lists.py): verifica formatacao de listas em linguagem natural com diferentes iteraveis e tamanhos -> 1 assercao -> segue FIRST (rapido, independente, repetivel, auto-validavel, oportuno).
2. 	est_natural_list com lista vazia [] (	ests/test_lists.py): verifica retorno vazio para entrada vazia -> 1 assercao -> segue FIRST.
3. 	est_natural_list com gerador/iterador (	ests/test_lists.py): verifica consumo de iteraveis preguicosos -> 1 assercao -> segue FIRST.
4. 	est_intcomma (	ests/test_number.py): verifica separacao de milhares em numeros inteiros -> 1 assercao -> segue FIRST.
5. 	est_intword (	ests/test_number.py): verifica abreviacao por escala (milhao, bilhao etc.) -> 1 assercao -> segue FIRST.
6. 	est_apnumber (	ests/test_number.py): verifica estilo AP para numeros pequenos vs. digitos -> 1 assercao -> segue FIRST.
7. 	est_ordinal (	ests/test_number.py): verifica sufixos ordinais (1st, 2nd, 3rd etc.) -> 1 assercao -> segue FIRST.
8. 	est_metric valores comuns (	ests/test_number.py): verifica prefixos SI com unidades e precisao padrao -> 1 assercao -> segue FIRST.
9. 	est_metric_edge_cases (	ests/test_number.py): verifica zeros, valores extremos (1e35, 1e-35), arredondamento e NaN -> 1 assercao por caso parametrizado -> segue FIRST.
10. 	est_naturaldelta (	ests/test_time.py): verifica diferenca de tempo formatada de forma legivel -> 1 assercao -> segue FIRST.
11. 	est_naturaltime com when explicito (	ests/test_time.py): verifica tempo relativo a um instante fixo -> 1 assercao -> segue FIRST.
12. 	est_naturaltime sem when explicito (	ests/test_time.py): verifica tempo relativo ao momento atual -> 1 assercao -> atencao ao Independent/Repeatable se depender do relogio do sistema sem controle de tempo.
13. 	est_precisedelta (	ests/test_time.py): verifica detalhamento fino de intervalos de tempo -> 1 assercao -> segue FIRST.
14. 	est_date_and_time (	ests/test_time.py): verifica formatacao amigavel de datas/horarios -> 1 assercao -> pode sofrer efeito de fuso/locale se o ambiente variar.
15. 	est_i18n / traducao (	ests/test_i18n.py): verifica formatacao/traducao conforme idioma ativo -> 1 assercao -> atencao ao Independent se alterar estado global de traducao/locale sem restaurar.

## Dubles (Meszaros) e dependencias externas
- Na amostra observada, a suíte foca em testes parametrizados diretos sobre funcoes puras/de formatacao (sem uso intensivo de mocks/fakes complexos).
- Dependencias externas principais nesses modulos sao o **relogio/data atual** (no tempo relativo) e o **estado global de idioma/locale** (i18n). Quando um teste nao fixa o momento ou nao isola/restaura o idioma, o resultado pode variar conforme o ambiente ou a ordem de execucao.