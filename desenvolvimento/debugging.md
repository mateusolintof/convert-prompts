# 🐛 Debugging

## 1. Análise de Bug Completa

### Objetivo
Identificar e resolver bugs de forma sistemática

### Prompt
```
Ajude a debuggar este problema:

**🎯 Comportamento Esperado:**
{comportamento_esperado}

**🚨 Comportamento Atual:**
{comportamento_atual}

**💻 Código Relacionado:**
```
{codigo}
```

**🔍 Logs/Erros:**
{logs_erros}

**🌐 Ambiente:**
- Linguagem: {linguagem}
- Framework: {framework}
- Browser/OS: {ambiente}

Por favor:
1. **Identifique** as possíveis causas
2. **Priorize** por probabilidade
3. **Sugira** passos de debugging
4. **Forneça** soluções com código
5. **Recomende** testes preventivos
```

### Variáveis
- `{comportamento_esperado}`: O que deveria acontecer
- `{comportamento_atual}`: O que está acontecendo
- `{codigo}`: Código com problema
- `{logs_erros}`: Mensagens de erro
- `{linguagem}`: Tecnologia usada
- `{framework}`: Framework/libs
- `{ambiente}`: Contexto de execução

### Tags
#debugging #bug-fix #troubleshooting

---

## 2. Debug de Performance

### Objetivo
Identificar problemas de lentidão e consumo de recursos

### Prompt
```
Este código está com problemas de performance:

```
{codigo_lento}
```

**Sintomas:**
- {descricao_lentidao}
- Tempo atual: {tempo_atual}
- Tempo esperado: {tempo_esperado}

**Contexto:**
- Volume de dados: {volume}
- Frequência de execução: {frequencia}

Analise e forneça:
1. **Profiling** do código
2. **Pontos críticos** identificados
3. **Soluções otimizadas** com código
4. **Métricas** para acompanhar melhoria
```

### Tags
#performance #profiling #otimizacao

---

## 3. Debug de Integração

### Objetivo
Resolver problemas em APIs e integrações

### Prompt
```
Problema na integração com {sistema_externo}:

**📋 Request:**
```
{request_data}
```

**📨 Response:**
```
{response_data}
```

**❌ Erro:**
{mensagem_erro}

**🔗 Documentação da API:**
{link_documentacao}

Analise:
1. **Valide** request/response
2. **Compare** com documentação
3. **Identifique** discrepâncias
4. **Sugira** correções
5. **Implemente** retry/fallback se necessário
```

### Tags
#api #integracao #debugging #http