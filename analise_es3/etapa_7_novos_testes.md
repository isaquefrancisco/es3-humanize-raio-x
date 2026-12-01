# Etapa 7 - Contribuicao: novos testes (metric)

- Funcao escolhida: humanize.metric(value, unit="", precision=3) em src/humanize/number.py.
- Justificativa: funcao publica de formatacao com prefixos SI e fallback para notacao cientifica, com complexidade ciclomatica moderada-alta e multiplos casos de borda.
- Evidencia de teste: nos casos extremos 1e35 e 1e-35 com unidade "m", a funcao retornou formatacao com notacao x 10 e sobrescrito em vez de notacao exponencial com e+/e-.