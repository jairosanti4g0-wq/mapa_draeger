# mapa_draeger

Mapa de pendências Dräger (chamados técnicos por hospital).

## Arquivos
- `mapa-pendencias.html`: front-end isométrico. Lê e grava na tabela `public.pendencias` do projeto Supabase `ktexiyczfzbsfqxbpasi`.
- `scheduled_task_prompt.md`: prompt da varredura de 4 horas que atualiza `pendencias` a partir do Outlook.

## Pontos de atenção
- O `syncRemote` do HTML apaga no banco as linhas que não existem no SEED local. Antes de salvar pelo mapa, o SEED deve refletir o banco.
- A varredura classifica status pelo assunto dos e-mails, sem ler o corpo. Revise as linhas marcadas como provisórias.
