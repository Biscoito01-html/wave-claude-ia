---
name: exemplo-deploy
description: Skill de exemplo para demonstrar o sistema de skills do OpenClaude via frontend
when_to_use: Quando o usuário digitar /exemplo-deploy no chat
allowed-tools: Bash, Read, Glob
---

# Skill: Exemplo de Deploy

Esta é uma skill de exemplo que demonstra que o sistema de skills está funcionando via frontend.

## O que esta skill faz

1. Verifica o diretório de trabalho atual
2. Lista os arquivos do projeto
3. Exibe informações do ambiente

## Passos

Execute os comandos abaixo para confirmar que a skill foi carregada corretamente:

```bash
echo "✅ Skill carregada com sucesso!"
echo "Diretório: $(pwd)"
echo "Data: $(date)"
```

Após confirmar o funcionamento, você pode editar este arquivo em:
`.claude/skills/exemplo-deploy/SKILL.md`

E criar novas skills em pastas separadas dentro de:
`.claude/skills/`

## Como criar suas próprias skills

1. Crie uma pasta em `.claude/skills/nome-da-skill/`
2. Crie um arquivo `SKILL.md` dentro dela com frontmatter YAML
3. Reinicie o servidor Bun (`npm run dev:http`)
4. Use `/nome-da-skill` no chat do frontend
