# CUT 2.0
Substitua os arquivos do repositório pelos arquivos deste ZIP, na raiz (api/diet.js dentro de api). Preserve o mesmo domínio para manter localStorage e IndexedDB. Faça backup antes.

Na Vercel configure OPENAI_API_KEY, CUT_AI_ENABLED=true, UPSTASH_REDIS_REST_URL e UPSTASH_REDIS_REST_TOKEN (banco Redis REST Upstash). Opcional CUT_DAILY_LIMIT (padrão 30 tentativas globais por dia UTC) e OPENAI_MODEL. Remova CUT_ACCESS_TOKEN se desejar. Faça redeploy. Sem Redis a IA fica indisponível por segurança; as funções locais continuam. Limite de 3 tentativas por IP/dia, não por usuário autenticado; IP compartilhado divide limite. Não é garantia de teto financeiro. Desative recarga automática e monitore saldo. Nunca publique chaves no GitHub.

Teste: gerar dieta, seguir dieta, marcar refeições, criar dieta manual, adicionar alimentos, compartilhar PNG, registrar fotos, alternar tema e restaurar backup. O banco local de alimentos é inicial e aproximado; macros de refeições antigas podem não existir. Não há login, sincronização, registro de treino ou publicação automática em redes sociais. PNG transparente pode ser convertido por aplicativos terceiros. Dados locais e fotos permanecem no dispositivo; perfil e pedido são enviados à API ao gerar dieta. Não substitui orientação nutricional.

## CUT 2.1
Nova aba Treino: cronômetro persistente por timestamps, pausa, registro manual, histórico, edição e exclusão. Treinos são armazenados localmente e incluídos no backup existente. CUT Share mostra a duração total do dia ou a duração do treino escolhido no histórico. Não requer IA. A contagem é recalculada ao voltar ao aplicativo; não depende de execução contínua em segundo plano. Teste no dispositivo antes de publicar.
