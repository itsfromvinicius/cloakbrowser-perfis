# PR 188 — pendências de integração

Comparação com `itsfromvinicius/cloakbrowser-perfis`, main `a9fdf1a`.

## Preparado nesta branch

- AGENTS.md incorpora as regras atuais de revisão e caminhos sensíveis da main, preservando o fluxo privado e a entrega de prévias autenticadas.
- scripts/freios/limites.json passa a ser exatamente o da main. Mantém kyphrzer como colaborador e não carrega as concessões locais de autoria herdada. Isso não equivale a uma aprovação desses commits: a autoria histórica continua sujeita ao CI e à decisão do dono.

## Decisões que precisam de revisão do Vinicius

1. **backend/atualizacao_release.py**: a main fixa releases de `itsfromvinicius/cloakbrowser-perfis`; a versão local separa o original e o canal Clocap. Definir de onde o app deve baixar seus pacotes e validar os testes do atualizador antes de integrar.
2. **backend/browser_manager.py**: a main centraliza argumentos em `argumentos_do_navegador`; a versão local inclui controle do agente, monitor de conexão e abertura no Mac. Conciliar os lançamentos sem reintroduzir a alteração de profundidade de cor retirada na main. Exige prova com navegador real e verificação das impressões digitais.
3. **backend/database.py**: a main adiciona `device_scale_factor`; a versão local extrai o esquema para `profile_schema` e inclui dados e titularidade do CRM. Transportar a coluna para o esquema extraído e provar migração de cópias dos dois bancos, preservando perfis e seus dados. Não executar migração no banco real do usuário.

A main ainda não foi mesclada nesta branch. Resolver esses pontos exige conferir também os arquivos que o Git combinaria automaticamente (models, profile_os e testes): ausência de marcador de conflito não prova compatibilidade.

## Verificação

- JSON da configuração validado e comparado byte a byte com a main.
- Diff sem erros de whitespace.
- A simulação `git merge-tree --write-tree HEAD vinicius/main` deve listar somente os três arquivos de backend acima.
- Este preparo não altera código de execução. Não repete nem substitui os testes de produto, o CI, a revisão independente ou a Prova real do PR completo.
