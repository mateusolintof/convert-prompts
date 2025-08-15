# 🔍 Code Review

## 1. Análise Completa de Código

### Objetivo
Revisão detalhada focando em qualidade, performance e manutenibilidade

### Prompt
```
Analise este código {linguagem} e forneça um code review detalhado:

[CÓDIGO AQUI]

Avalie:

**🏗️ Arquitetura & Design**
- Separação de responsabilidades
- Padrões de design aplicados
- Coesão e acoplamento

**🚀 Performance**
- Complexidade algorítmica
- Uso de memória
- Gargalos potenciais

**🛡️ Segurança**
- Vulnerabilidades óbvias
- Validação de inputs
- Tratamento de erros

**📚 Manutenibilidade**
- Legibilidade do código
- Documentação necessária
- Testes sugeridos

**✨ Sugestões de Melhoria**
- Refatorações específicas
- Código melhorado (quando aplicável)
```

### Variáveis
- `{linguagem}`: JavaScript, Python, PHP, etc.

### Tags
#code-review #qualidade #performance #seguranca

---

## 2. Review Focado em Performance

### Objetivo
Análise específica de performance e otimização

### Prompt
```
Analise a performance deste código {linguagem}:

[CÓDIGO AQUI]

Foque em:

1. **Complexidade Big O** atual
2. **Gargalos identificados**
3. **Otimizações específicas** com código
4. **Trade-offs** de cada otimização
5. **Métricas** para medir melhorias

Priorize soluções que mantenham a legibilidade.
```

### Tags
#performance #otimizacao #big-o

---

## 3. Security Code Review

### Objetivo
Identificar vulnerabilidades de segurança

### Prompt
```
Realizar security review neste código {linguagem}:

[CÓDIGO AQUI]

Verifique:

🔴 **Vulnerabilidades Críticas**
- SQL Injection
- XSS
- CSRF
- Authentication bypass

🟡 **Riscos Médios**
- Exposição de dados sensíveis
- Validação insuficiente
- Rate limiting

🟢 **Melhorias de Segurança**
- Input sanitization
- Output encoding
- Error handling seguro

Para cada issue: Severidade + Solução + Código corrigido.
```

### Tags
#security #vulnerabilidades #owasp