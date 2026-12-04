# SIGA HUB v0.10 Clean

Frontend sem registros iniciais. Não contém importações, credenciais, usuários ou fotos. Não apaga dados do ambiente atual.

## Instalação isolada
1. Crie outro projeto Supabase e outro projeto Vercel.
2. Instale somente a estrutura do banco (tabelas, funções, triggers, views, RLS, grants e buckets privados). Use as migrations estruturais 001–009 e as alterações de orçamento posteriores, sem executar seeds/importações de registros. Alternativamente, exporte somente o esquema public do banco atual e restaure no novo projeto, incluindo separadamente as políticas e configurações dos buckets Storage e o trigger de criação de perfil em auth.users. Não copie auth.users, dados de tabelas nem objetos Storage. Este ZIP não contém a estrutura inicial completa.
3. Confirme as migrations 016 e 017 inclusas; execute apenas se ainda não aplicadas. Não execute os pacotes de importação.
4. Configure autenticação por convite e convide o primeiro administrador. Ative seu perfil como producao no novo banco.
5. Configure as variáveis de ambiente com a URL e chave publishable do NOVO projeto. Nunca use service_role no frontend. Node 20+, npm install, npm run build.
6. No hub, use Ciclos, Frentes e Categorias para cadastrar sua configuração inicial. Cadastre um ciclo ativo antes de criar tarefas e itens de orçamento.

A versão Clean consulta dados reais: apontar para o banco antigo exibirá seus registros. Nenhuma operação destrutiva é fornecida. Upload de fotos e arquivamento de tarefas preservados da v0.10. Build e integração ainda não homologados. Logo tipográfico e fonte alternativa mantidos.

## Notas da versão anterior
# SIGA HUB V2 — frontend inicial 0.7

Next.js App Router, React, TypeScript e CSS. Sem hub_state, sem dados fictícios. Use Node 20+. Copie .env.example para .env.local e preencha URL e chave publishable (ou anon legada) do NOVO projeto Supabase. Nunca use service_role. Execute npm install, npm run dev; para deploy, npm run build e configure as mesmas variáveis na Vercel. Convide usuários pelo Supabase e ative os perfis conforme as migrations.

Inclui login por senha, sessão no navegador, navegação por perfil, dashboard, consultas e formulários básicos para tabelas principais. RLS do banco é a autoridade; filtros de menu não são segurança. Não há recuperação de senha nem fluxo de aceitação de convite implementado. O dashboard usa o ciclo ativo mais recente acessível. Notificações e auditoria dependem da migration 008; antes dela exibem erro da API. Não há integração real testada, nem build validado neste ambiente. Campos de views precisam ser conferidos no catálogo real (especialmente mensalidades). Consultas limitadas a 1000 registros, sem paginação.

Pendentes: atribuição múltipla, dependências, itens de checklist, itens de orçamento/cotações/compras, variantes/movimentações, participação por ciclo, RPCs de frequência e financeiro, upload e publicação de materiais, comprovantes, notificações lidas, recuperação de senha, convites, calendário completo, testes RLS, tipos gerados do Supabase e homologação. Formulários são básicos; não cobrem todas as regras de negócio. Logo tipográfico provisório; fonte Oferta do Dia usa fallback Archivo até instalação local autorizada. CSS próprio, não Tailwind. Não inclui dados nem credenciais.

## Atualização 0.8
Execute migrations/011_budget_models.sql no Supabase antes do deploy. Modelos e grades são planejamento separado das alocações existentes; preços por tamanho e sincronização automática da quantidade ainda não implementados. Quantidades desconhecidas ficam nulas. Não execute novamente a migration após sucesso. Build e integração precisam ser testados no ambiente real.

## Atualização v0.9
Execute PACOTE_01_orcamentos_v2.sql e depois migrations/016_save_budget_model.sql no Supabase antes de publicar. O cadastro de grades usa RPC transacional e variantes relacionais. Preços específicos e distribuição usam as tabelas do pacote 01. Não inclui credenciais, logo ou fonte proprietária. Teste login, cadastro de grade e compra em ambiente de teste antes de usar em produção.

## v0.10
Execute migrations/017_budget_photos.sql antes do deploy. Fotos privadas JPG/PNG/WebP até 5 MB. Remoção desvincula a foto, preservando o objeto. Excluir tarefa arquiva o registro.
