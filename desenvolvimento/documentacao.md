# 📝 Documentação

## 1. README Completo

### Objetivo
Gerar documentação completa e profissional para projetos

### Prompt
```
Crie um README.md completo para este projeto:

**Projeto:** {nome_projeto}
**Descrição:** {descricao_breve}
**Tecnologias:** {tech_stack}
**Tipo:** {tipo_projeto}

Incluya:

# {Nome do Projeto}

## 📋 Sobre
[Descrição detalhada do problema que resolve]

## ✨ Funcionalidades
- [ ] Feature 1
- [ ] Feature 2

## 🚀 Tecnologias
[Lista com badges se possível]

## 📦 Instalação
```bash
[Comandos passo a passo]
```

## 🎯 Como usar
[Exemplos práticos com código]

## 🔧 Configuração
[Variáveis de ambiente, configs]

## 🤝 Contribuindo
[Guidelines para contribuição]

## 📄 Licença
[Informação de licença]

## 👥 Autores
[Créditos]

Use emojis, seja claro e direto.
```

### Variáveis
- `{nome_projeto}`: Nome do projeto
- `{descricao_breve}`: Resumo em 1 linha
- `{tech_stack}`: Tecnologias usadas
- `{tipo_projeto}`: Web app, API, lib, etc.

### Tags
#documentacao #readme #projeto

---

## 2. Documentação de API

### Objetivo
Documentar endpoints de API de forma clara

### Prompt
```
Documente esta API:

**Base URL:** {base_url}
**Autenticação:** {auth_type}

**Endpoints:**
{lista_endpoints}

Para cada endpoint, forneça:

## `{METHOD} /endpoint`

### Descrição
[O que faz]

### Parâmetros
| Nome | Tipo | Obrigatório | Descrição |
|------|------|-------------|----------|
| param | string | sim | Descrição |

### Request Example
```json
{
  "exemplo": "dados"
}
```

### Response Examples

**✅ Success (200)**
```json
{
  "status": "success",
  "data": {}
}
```

**❌ Error (400)**
```json
{
  "status": "error",
  "message": "Erro descrição"
}
```

### Códigos de Status
- 200: Sucesso
- 400: Bad Request
- 401: Unauthorized
- 500: Server Error
```

### Tags
#api #documentacao #endpoints

---

## 3. Comentários de Código

### Objetivo
Gerar comentários úteis e JSDoc para funções

### Prompt
```
Crie comentários JSDoc/Docstring para esta função:

```
{codigo_funcao}
```

Incluya:
- Descrição clara do propósito
- @param para cada parâmetro com tipo e descrição
- @returns com tipo e descrição
- @throws para exceções possíveis
- @example com uso prático
- @since versão se aplicável

Estilo: Claro, conciso, sem obviedades.
```

### Tags
#comentarios #jsdoc #codigo