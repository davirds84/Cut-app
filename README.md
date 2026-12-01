# CUT. V1.0
Protótipo pessoal. Abra a pasta no VS Code. Para testar a interface use um servidor local (ex.: python -m http.server 8000). A IA só funciona com backend Vercel.

## Publicar
1. Envie os arquivos desta pasta para um repositório GitHub.
2. Importe o repositório na Vercel, framework Other, sem build command.
3. Em Settings > Environment Variables, configure OPENAI_API_KEY (chave da sua conta API), CUT_ACCESS_TOKEN (senha longa aleatória escolhida por você), opcional OPENAI_MODEL (modelo compatível com Chat Completions e JSON; padrão gpt-4o-mini).
4. Faça deploy. Abra no Safari > Compartilhar > Adicionar à Tela de Início.
5. Na aba IA, informe o código CUT_ACCESS_TOKEN para gerar dieta. API tem cobrança separada; configure limites de uso na conta. Não publique o código de acesso.

Fotos e histórico ficam no navegador, sem sincronização. Exporte backups regularmente e guarde-os em local privado; contêm fotos e dados pessoais sem criptografia adicional. Apenas perfil e pedido alimentar são enviados ao backend/IA, não fotos. O plano inicial é estimativo. A validação da IA verifica consistência aritmética, não segurança clínica nem composição real dos alimentos. Não indicado para menores, gestantes ou condições clínicas sem orientação profissional. Não há autenticação multiusuário, limitação de requisições ou comparação selecionável de fotos nesta versão. Histórico exibe fotos por registro. Antes de uso comercial, implementar esses recursos, revisão nutricional, privacidade e controles de custo.
