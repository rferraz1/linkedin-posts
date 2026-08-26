# Rascunhos de posts — LinkedIn

Mais recente no topo. Cada entrada é gerada a partir da atividade real de código da semana. Sempre revisar antes de publicar — marcar como "publicado" (com data) depois que sair no LinkedIn de verdade.

## 2026-08-26 — Visão geral: 4 projetos reais, 4 histórias honestas

**Status:** rascunho, aguardando publicação manual.

**Imagens (anexar em ordem):** `posts/imagens/2026-08-26-portfolio-4-projetos/01-capa.svg`, `04-log-triage.svg`, `02-fine-tune.svg`, `05-semantic-search.svg`, `03-code-reviewer.svg`

**Texto:**

Nas últimas semanas venho publicando os projetos de IA/API que uso pra aprender de verdade — sempre com chave de API real e resultado honesto, incluindo quando dá errado. Um resumo de 4 deles:

🔧 ai-log-triage — nasceu de um problema real do meu estágio de Infraestrutura de TI: ler log de erro é lento, e a primeira pergunta é sempre "por onde eu começo?". O CLI manda o log pra Claude e pede causa provável + severidade + sugestão — e se não tiver informação suficiente, o modelo é instruído a admitir em vez de inventar diagnóstico.

🧠 fine-tune-sentiment-classifier — fine-tuning de verdade de um BERT multilíngue, loop em PyTorch puro (sem Trainer). Resultado honesto: acurácia foi de 50% (aleatório) pra 66,7% depois do fine-tuning, loss caiu de 0.70 pra 0.0025 — documentei o overfitting real que aconteceu no processo, não só a foto bonita do resultado final.

🔍 transformer-semantic-search — busca semântica com embeddings de um transformer pré-treinado de verdade (all-MiniLM-L6-v2), rodando local. O corpus de teste mistura tecnologia e educação física — meus dois mundos.

🛡️ ai-code-reviewer-cli — revisa diff de git com Claude e retorna achados estruturados (arquivo, severidade, comentário) via tool use, não texto solto. O smoke test planta um bug clássico de SQL injection numa query e confirma que o revisor pega — prova automatizada, não só confiança.

Todo repo é público, com README explicando não só o "o quê" mas o "por quê foi construído assim".

github.com/rferraz1

#TransiçãoDeCarreira #Python #IA #DesenvolvimentoJunior

