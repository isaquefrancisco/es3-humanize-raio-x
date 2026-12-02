# Etapa 6 - Testabilidade

## Trechos analisados e diagnostico
- Relogio / tempo relativo (src/humanize/time.py): depender do horario atual sem injetar ou controlar a fonte de tempo dificulta testes isolados e repetiveis.
- Estado / idioma global (src/humanize/i18n.py): alterar ou depender de estado global de traducao/locale pode afetar outros testes se nao houver isolamento ou restauracao.
- Principio de projeto envolvido: desacoplamento / inversao de dependencia e evitar estado global compartilhado.

## Antes e depois da refatoracao e esboco de teste
- Antes: funcao consulta o relogio/estado diretamente sem parametro opcional para controle nos testes.
- Depois: aceitar parametro opcional de referencia/relogio (ex.: 
ow=None) mantendo o comportamento padrao quando omitido.
- Esboco de teste: passar um instante fixo e verificar a saida esperada de forma deterministica.