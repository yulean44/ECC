# ECC — Everything Claude Code (nota de referência)

Atalho pessoal para o **ECC**, de Affaan Mustafa. Não copio o projeto aqui: uso sempre o oficial.

- Repositório oficial: https://github.com/affaan-m/ECC
- Site: https://ecc.tools
- Licença: MIT. Não é da Anthropic, apesar do nome.

> ⚠️ O próprio README do ECC avisa que cópias e espelhos de terceiros podem conter malware. Instale só do repositório oficial.

## O que é

Um conjunto de agentes, skills, comandos, hooks, regras e memória que melhora o trabalho de agentes de programação (Claude Code, Codex, Cursor, OpenCode, Gemini e outros). Tem cerca de 72 agentes, 328 skills e 99 comandos, além do scanner de segurança AgentShield.

Funciona no **Claude Code** (terminal, desktop ou web), não no chat comum do Claude.

## Como instalar

Dentro do Claude Code:

```text
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

Ou com o assistente guiado (precisa de Node.js 18+, Git e Claude Code 2.1+):

```bash
npx ecc-universal setup
```

Cuidados:
- Use **um** método só. Não misture plugin com instalação manual.
- O plugin não traz as regras. Copie só as que quiser:
  ```bash
  git clone https://github.com/affaan-m/ECC.git
  mkdir -p ~/.claude/rules/ecc
  cp -R ECC/rules/common ~/.claude/rules/ecc/
  ```
- Os servidores MCP do plugin não ligam sozinhos.
- O Memory Vault (`ecc memory`) precisa do pacote npm `ecc-universal` à parte.

## Onde ele me ajuda

### Sites (Hotel Vila Nova do Príncipe, Planeta de Estudos)
- `planner` e `/plan`: planejar uma mudança grande antes de mexer.
- `code-reviewer` e `/code-review`: revisar o código.
- `e2e-testing`: testar o site no navegador.
- `security-review` e `/security-scan`: checar formulário de reserva, login e chaves de API.
- `/build-fix`: resolver erro de build.

### Freelas (Workana)
- `frontend-slides`: apresentações em HTML.
- `investor-materials`: pitch deck, one-pager, memorando.
- `market-research`: pesquisa de mercado e concorrentes, com fontes.
- `chief-of-staff`: organizar e rascunhar respostas a clientes.

### Textos e conteúdo
- `article-writing`: textos longos na minha voz.
- `content-engine`: reaproveitar um conteúdo em várias redes.

### Projetos longos
- `/save-session` e `/resume-session`: retomar de onde parei.
- Hooks de memória e `continuous-learning-v2`: o agente aprende com as sessões.

### Organização e segurança
- `skill-stocktake`: revisar as skills que já tenho.
- AgentShield: analisar configuração, permissões e segredos antes de publicar algo.

### Onde não ajuda
Não tem skills de estudo de medicina. Para OSCE, AV2, questões e resumos, continuo com as minhas skills (ex.: `raio-x-materia`).
