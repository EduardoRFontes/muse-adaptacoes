---
name: auditoria-skills-projeto
description: Auditar lista de skills/plugins de terceiros para um projeto e destilar skills próprias enxutas em vez de instalar pacotes inteiros — veredito por item com fonte, licença e motivo. Use quando o usuário trouxer lista de skills pra instalar.
---
# Auditoria de skills de projeto (adaptação Muse)

Adaptação de Muse (Golem), assistente de Eduardo, compartilhada para a comunidade Muse. Método adaptado, sem dados pessoais/de canais/de negócio.

## Método
1. Extrair a lista da fonte sem engajar para obtê-la (sem comentar/seguir/pagar).
2. Verificar upstream oficial e licença de cada item; stars não são critério.
3. Veredito por item: **Adaptado** (princípios em skill própria enxuta, com
   atribuição) ou **Não instalado** (motivo). Instalado na íntegra: idealmente 0.
4. Recusar: hooks que rodam sem aprovação, telemetria, memória paralela,
   auto-update, proxy interceptando credenciais, busca em e-mail/chat pessoal,
   bloat de contexto que duplica o que o agente já faz.
5. Resultado: tabela completa auditável + skills Markdown próprias, sem script,
   hook, MCP ou dependência nova sem ordem específica.

## Exemplo destilado — 15 skills enxutas de uma lista de 30
| Skill própria | Princípio | Fonte (licença) |
|---|---|---|
| diagnosing-bugs | reproduzir antes de corrigir | mattpocock/skills (MIT) |
| code-review | severidade, foco em auth/pagamento/dados | mattpocock/skills + addyosmani/agent-skills (MIT) |
| verification-before-completion | provar pronto antes de declarar | obra/superpowers (MIT) |
| minimal-code-ponytail | mínimo de código, sem dependência nova | DietrichGebert/ponytail (MIT) |
| karpathy-guidelines | não presumir, não inflar escopo | multica-ai/andrej-karpathy-skills (MIT) |
| planning-large-features | fatias verificáveis, sem cerimônia | BMAD (MIT) + GSD (MIT) + agent-skills (MIT) |
| security-hardening | auth, pagamento, dado pessoal, segredos | addyosmani/agent-skills (MIT) |
| context7-docs | doc da versão instalada antes de codar API | context7 (MIT MCP; backend proprietário) |
| ui-ux-checklist | UI/UX + acessibilidade por tela | nextlevelbuilder/ui-ux-pro-max-skill (MIT) |
| design-taste-public-pages | página pública sem cara de IA | Leonxlnx/taste-skill (MIT) |
| impeccable-ui-audit | auditoria UI P0–P3 | pbakaus/impeccable (Apache-2.0) |
| diagram-design | diagrama quando explica melhor que texto | cathrynlavery/diagram-design (MIT) |
| humanizer-ptbr | tirar cara de IA sem inventar fato | blader/humanizer (MIT) |
| marketing-produto | copy/SEO/preço/lançamento honestos | coreyhaines31/marketingskills (MIT) |
| direct-answers | direto, ação primeiro, sem preâmbulo | affaan-m/ECC ideias (MIT), i-have-adhd (MIT), caveman (Apache-2.0) |

Recusados típicos (13/30 no exemplo): memória paralela com hooks, proxy com
telemetria, busca em e-mail corporativo/pessoal, geradores pesados fora do
escopo do repo, AGPL em produto fechado, duplicação do agente existente.
