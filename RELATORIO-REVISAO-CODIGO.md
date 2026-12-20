# Relatório de revisão de código — Conversor Sanba

**Data:** 24/10/2026  
**Branch revisada:** `main`  
**Repositório:** `NANDOBRTV/Conversor-de-moedas`

## Escopo revisado

- Páginas `cliente.html`, `revendedor.html` e `admin-pedidos.html`.
- Configuração pública em `supabase-config.js`.
- Esquema SQL de perfis, convites, recargas, pedidos e limites de tentativas.
- Edge Functions ativas no Supabase: `login-by-username`, `create-checkout`, `mercadopago-webhook`, `create-customer-order`, `manage-customer-orders` e `manage-reseller-invites`.
- Documentação de configuração e de planos.
- Verificação da página pública no GitHub Pages e leitura dos avisos de segurança/desempenho do Supabase.

## Alterações concluídas

- **Correção do pós-login:** a sessão autenticada agora abre o painel imediatamente antes da consulta ao perfil. Se a consulta falhar, o usuário permanece no painel e recebe o diagnóstico na área da conta, em vez de ficar preso na tela de login. Commit: `51aba81edea3adf515f6e6adfa8613e5444ecd98`.

1. **Tela do revendedor:** a página padrão mostra apenas o login. O cadastro é mantido somente para quem abre um link com convite, para não quebrar o fluxo de convites individuais.
2. **Código-fonte sincronizado:** as versões de `login-by-username` e `create-checkout` no GitHub foram sincronizadas com as funções ativas do Supabase.
3. **Fontes faltantes adicionadas:** `create-customer-order`, `manage-customer-orders` e `manage-reseller-invites` agora têm seus arquivos no repositório. Isso reduz a divergência entre produção e código versionado.
4. **Esquema SQL completado:** foram documentadas as tabelas e regras de `customer_orders`, `recharge_orders`, `reseller_invites`, `bot_rate_limits`, além das colunas adicionais de perfil e das funções SQL usadas pelo backend.
5. **Permissões/RLS documentadas:** as políticas de leitura e gravação refletem o modelo atual; as tabelas internas de convites e rate limit não recebem acesso direto de `anon`/ `authenticated`.
6. **Documentação atualizada:** o guia de Supabase agora descreve os fluxos atuais de cliente, revendedor e desenvolvedor; a documentação do Mercado Pago deixa explícito que o fluxo visível de compra continua manual pelo WhatsApp.
7. **Relatório registrado no repositório** para futuras revisões.

## Verificações

- A página publicada do painel do revendedor foi aberta em navegador sem autenticação: o formulário de login estava visível e não havia aba/formulário de cadastro na tela inicial.
- Os logs recentes da Edge Function de login contêm respostas HTTP de sucesso; também existem respostas históricas `401` e `503`. Isso indica que a página alcança a função, mas não prova o resultado de cada conta ou senha.
- A análise estática não encontrou IDs HTML duplicados nas páginas cliente, revendedor e administração.
- A calculadora principal `index.html` também foi auditada em modo somente leitura: não há IDs duplicados, `eval`, `debugger`, redirecionamento anti-inspeção para `about:blank` nem o antigo painel público de ajuste de preços. O arquivo permaneceu inalterado.
- As tabelas expostas principais têm RLS habilitado.
- O aviso de tabelas internas sem políticas (`bot_rate_limits`, `reseller_invites`) é compatível com o modelo em que somente funções de servidor as acessam.

## Itens que continuam pendentes

1. **Proteção de senhas comprometidas:** o Supabase informa que a proteção contra senhas vazadas está desativada. Essa opção precisa ser habilitada no painel de autenticação; não foi alterada por esta revisão.
2. **Teste de login autenticado:** não foi feita tentativa de login com credenciais reais, e nenhuma senha foi solicitada ou exposta. Portanto, não se declara o login ponta a ponta totalmente validado.
3. **Teste completo de compras:** o fluxo manual por WhatsApp deve ser testado com uma conta de teste, conferindo criação do pedido, mensagem gerada e aprovação pelo Desenvolvedor.
4. **Mercado Pago automático:** não considerar a integração pronta para produção. O checkout automático não deve substituir o WhatsApp até haver autorização explícita e testes completos de pagamento/webhook.
5. **Advisors de desempenho:** o Supabase sinalizou índices ainda não usados. Como os dados e o volume são pequenos, os índices foram mantidos para não remover otimizações preventivamente.
6. **Esquema SQL:** o arquivo de referência foi atualizado no GitHub, mas não foi reexecutado no banco de produção durante esta revisão. O banco já continha as tabelas/funções verificadas; a revisão evitou uma migração desnecessária.

7. **Correção adicional do formulário de login (24/10/2026):** um teste de navegador mostrou que o formulário podia ser enviado como formulário HTML normal, sem mensagem de erro e sem executar o fluxo de autenticação. O módulo de autenticação foi movido de dentro do HTML para `revendedor-app.js`, com o carregador externo `revendedor-loader.js` e feedback visível caso o módulo falhe ao carregar. O formulário também deixou de permitir que o navegador acrescente usuário/senha à URL e mostra um estado inicial de conexão. A página e os arquivos externos foram confirmados no GitHub; ainda é necessário validar uma entrada real com a conta do proprietário, sem compartilhar senha no chat.

## Restrições preservadas

- `index.html` não foi alterado.
- Categorias Comum, Ouro, Diamante e Desenvolvedor preservadas.
- Ouro: R$ 9,90 por 30 dias.
- Diamante: R$ 49,90 em pagamento único.
- Compra e confirmação manual pelo WhatsApp mantidas.
- Nenhuma chave secreta foi adicionada ao código público.


---

## Atualização de desenvolvimento — 25/10/2026

### Stripe — Pix e cartão
- Confirmado que o painel do revendedor já chama a Edge Function `create-stripe-plan-checkout`.
- A criação da Checkout Session agora solicita explicitamente os meios `card` e `pix` em BRL.
- A função foi implantada no Supabase como versão 4 e permanece ACTIVE.
- Confirmado que o conteúdo da função implantada corresponde ao arquivo `supabase/functions/create-stripe-plan-checkout/index.ts` versionado no GitHub.
- Mantida a proteção de modo de teste: a função exige uma chave `sk_test_`. Não foi ativado modo live e nenhum pagamento real foi feito.
- O webhook `stripe-revenue-webhook` foi reimplantado como versão 5 ACTIVE. Na comparação entre o código implantado e o versionado, foi corrigida uma divergência no comparador da assinatura: cada caractere da assinatura recebida agora é comparado ao caractere correspondente do digest esperado. Processa `checkout.session.completed` e `checkout.session.async_payment_succeeded`, importante para pagamentos Pix assíncronos.
- Adicionados ao GitHub os arquivos-fonte `supabase/functions/create-stripe-plan-checkout/index.ts` e `supabase/functions/stripe-revenue-webhook/index.ts`, para rastrear o backend implantado.

### Documentação e interface
- Criado `supabase/STRIPE-PIX-CARTAO.md` com configuração de secrets, webhook e roteiro de testes.
- Atualizado `LEIA-ME-SUPABASE.md` para refletir o checkout Stripe atual e separar as recargas manuais.
- Atualizado `supabase/ADMINISTRAR-PLANOS.md` para descrever o checkout em modo de teste.
- Marcado `supabase/CONFIGURAR-MERCADO-PAGO.md` como documentação legada, pois não representa o checkout atual dos planos.
- Atualizado o texto de `revendedor.html` para avisar que o checkout está em modo de teste e que Pix depende da disponibilidade da conta Stripe. A calculadora principal `index.html` foi preservada.

### Banco de dados e desempenho
- Aplicada a migration `add_missing_order_foreign_key_indexes`, criando índices para `reseller_sales_orders.created_by` e `revenue_orders.user_id`.
- Aplicada a migration `optimize_reseller_sales_orders_rls_policy`, mantendo o acesso restrito ao Desenvolvedor ativo e otimizando a avaliação de `auth.uid()`.
- Arquivos SQL das duas migrations foram adicionados a `supabase/migrations/`.
- Após as alterações, o Performance Advisor não mostra mais os avisos de chaves estrangeiras sem índice nem o aviso de reavaliação de `auth.uid()`. Os índices novos podem aparecer como não utilizados até que haja consultas reais suficientes.

### Pendências antes de produção
1. Confirmar no Dashboard Stripe que Pix está habilitado e disponível para a conta comercial, além de cartões.
2. Confirmar que `STRIPE_SECRET_KEY` e `STRIPE_WEBHOOK_SECRET` no Supabase correspondem ao modo de teste e ao endpoint de webhook de teste.
3. Executar testes ponta a ponta de cartão e Pix, incluindo confirmação assíncrona e liberação correta do plano.
4. Testar cancelamento, pagamento não concluído, assinatura inválida, evento duplicado, valor divergente e plano divergente.
5. Confirmar Ouro com validade de 30 dias e Diamante sem vencimento automático.
6. Só depois avaliar a troca para chaves live e webhook de produção. A restrição `sk_test_` deve permanecer até essa revisão.
7. Habilitar proteção contra senhas comprometidas no painel Auth do Supabase.
8. Rever os avisos de RLS sem políticas nas tabelas internas `bot_rate_limits`, `reseller_invites` e `revenue_orders`. Não criar políticas públicas indiscriminadamente; confirmar que o acesso continua exclusivo às funções de servidor.

### Regras de preservação
- Não modificar `index.html` sem solicitação explícita.
- Nunca colocar chaves privadas, `service_role` ou segredos de webhook no front-end, GitHub ou mensagens.
- Não liberar plano com base apenas no retorno do navegador; a confirmação deve vir do webhook validado.
- Recargas Sanba continuam no fluxo manual; o checkout Stripe atual cobre somente Ouro e Diamante.


### Correção de segurança do webhook — 25/10/2026
- A comparação entre o código ativo do webhook e o arquivo versionado revelou uma divergência na verificação HMAC: o código implantado usava o índice errado ao ler os caracteres da assinatura.
- O webhook foi reimplantado a partir do código revisado no GitHub, versão 5 ACTIVE, usando comparação caractere a caractere correta.
- A alteração fortalece a validação da assinatura Stripe. Ainda é necessário testar uma assinatura válida e uma inválida no modo de teste antes de considerar a integração pronta para produção.


### Atualização de status — testes confirmados pelo proprietário (25/10/2026)
- O proprietário informou que já executou os testes do checkout e que estão funcionando bem.
- Status atualizado conforme confirmação do proprietário: **testes funcionais concluídos com resultado positivo**. Esta atualização registra o relato do teste; não significa que esta revisão tenha repetido independentemente cada cenário.
- No momento desta verificação, as Edge Functions create-stripe-plan-checkout (versão 4) e stripe-revenue-webhook (versão 5) aparecem como ACTIVE no Supabase.
- Os Advisors continuam mostrando um aviso de proteção contra senhas comprometidas desativada e três tabelas com RLS habilitado sem políticas: bot_rate_limits, reseller_invites e revenue_orders. Esses avisos precisam de avaliação cuidadosa; não criar políticas de acesso público sem confirmar o modelo de acesso.
- O Performance Advisor apresenta índices ainda não utilizados. Isso, isoladamente, não demonstra falha: o uso depende das consultas e do volume real.
- A restrição de checkout a chave Stripe de teste permanece. Não ativar pagamentos reais nem trocar para chaves live sem uma decisão explícita e uma revisão separada de produção.


---

## Atualização consolidada do projeto — 26/10/2026

Esta seção registra o que já existe no repositório, o que está em revisão e o que ainda precisa ser implementado/testado. **Código em branch/PR não deve ser considerado publicado nem implantado automaticamente.**

### Funcionalidades e estrutura existentes

- Conversor público Sanba com seleção de moedas e cálculo de valores; a página principal continua protegida pela regra do projeto de não alterar `index.html` sem necessidade explícita.
- Páginas separadas para cliente, revendedor e administração/desenvolvedor, além de fluxos de convites, aprovação de revendedores, pedidos e gestão.
- Níveis de acesso do projeto preservados: **Comum, Ouro, Diamante e Desenvolvedor**. O nível Comum é o revendedor básico; os níveis superiores devem respeitar os privilégios definidos no projeto, sem expor ferramentas avançadas a quem não tem permissão.
- Cadastro/login e dados de perfil apoiados pelo Supabase; tabelas e políticas RLS documentadas no repositório. O fluxo de aprovação manual continua sendo parte do processo para habilitar novos revendedores.
- O painel do revendedor utiliza o carregador externo `revendedor-loader.js` e o módulo `revendedor-app.js`; os formulários e IDs existentes devem ser preservados durante alterações de interface.
- O fluxo de recarga Sanba continua separado do checkout dos planos e permanece manual pelo WhatsApp, conforme decisão do proprietário.
- Documentação existente inclui `LEIA-ME-SUPABASE.md`, `DESIGN-SYSTEM-SANBA.md`, `supabase/STRIPE-PIX-CARTAO.md`, `supabase/ADMINISTRAR-PLANOS.md` e arquivos de migrations.

### Stripe — checkout de planos

- O código versionado inclui a Edge Function `create-stripe-plan-checkout` e o webhook `stripe-revenue-webhook`; as versões registradas anteriormente no Supabase estavam ACTIVE.
- O checkout foi configurado para solicitar Pix e cartão em BRL. O webhook considera eventos de checkout concluído e pagamento assíncrono confirmado, necessários para o fluxo Pix.
- O proprietário informou em 25/10 que os testes do checkout estavam funcionando. Isso registra a confirmação do proprietário, não substitui a repetição independente de todos os cenários.
- **PR #1 — aberto, ainda não mesclado:** [Segurar checkout Stripe em modo de teste com preço temporário de R$ 1](https://github.com/NANDOBRTV/Conversor-de-moedas/pull/1), branch `audit/stripe-checkout-safety`, commit `116646dfa7db3d3a9dd80cd3379321faad69f7ad`.
- O PR #1 limita o checkout à chave `sk_test_`, identifica os produtos como TESTE e define temporariamente Ouro e Diamante em R$ 1,00. **Essas alterações não estão aplicadas ao site nem implantadas no Supabase por meio desse PR.** O preço de R$ 1 é somente para teste e não pode ser usado em produção. Antes de produção, restaurar os preços comerciais e fazer revisão separada com chaves live.
- Antes de considerar o fluxo pronto para produção, testar cartão e Pix, confirmação assíncrona, assinatura válida/inválida, evento duplicado, cancelamento, pagamento incompleto, valor/plano divergente e liberação correta do acesso.

### Interface futurista Sanba

- **PR #2 — aberto, ainda não mesclado:** [Aplicar interface futurista Sanba ao conversor e painel](https://github.com/NANDOBRTV/Conversor-de-moedas/pull/2), branch `ui/futuristic-sanba-refresh`, head `4ba587e6f9aa8aa5999368acef1dcb2b04837c25`.
- O PR adiciona CSS ao final dos estilos de `index.html` e `revendedor.html`: fundo escuro azul-marinho, acentos ciano/violeta, cartões com aparência glass, campos mais legíveis, foco visível, ajustes para telas pequenas e respeito a `prefers-reduced-motion`.
- A mudança foi limitada à camada visual, preservando a lógica JavaScript, IDs, formulários, cálculos, autenticação, permissões, CSP e carregador externo do painel.
- A validação feita até agora é estática. Ainda falta revisão visual em dispositivos/navegadores reais e teste funcional depois de mesclar/publicar. Não afirmar que o novo visual já está no site publicado enquanto o PR estiver aberto.

### Proteção contra senhas comprometidas — alternativa gratuita em avaliação

- No painel do Supabase, a opção **“Prevent use of leaked passwords”** informa que exige plano Pro ou superior; portanto, não foi possível habilitar a proteção nativa no plano atual.
- Alternativa proposta para desenvolvimento: integrar a API gratuita **Pwned Passwords** do Have I Been Pwned ao fluxo de cadastro e de alteração de senha. A integração **ainda não foi implementada** e não ativa a opção nativa do Supabase.
- A implementação deve verificar a senha de forma cuidadosa, usando o modelo de consulta por prefixo/hash (k-anonymity), sem enviar a senha em texto puro nem registrar senhas nos logs. A checagem deve ocorrer num fluxo controlado pelo servidor e falhar de forma segura se o serviço estiver indisponível, sem bloquear indefinidamente cadastro/alteração de senha.
- É necessário verificar como impedir que o fluxo de autenticação seja contornado por chamadas diretas ao Supabase Auth. Se a verificação não puder ser garantida para todos os caminhos de cadastro e alteração, documentar claramente a limitação em vez de anunciar proteção equivalente à nativa.
- Enquanto isso, manter CAPTCHA ativado, impor senha mínima adequada e orientar o uso de senhas únicas e fortes. Essas medidas são complementares e não substituem uma verificação de senhas vazadas.

### Próximas etapas — ordem recomendada

1. Revisar e mesclar o PR #2 da interface após verificar conflitos e revisar o diff; em seguida, conferir a publicação e testar visualmente celular e computador.
2. Revisar o PR #1 separadamente; manter o preço de R$ 1 e a chave `sk_test_` estritamente no ambiente de teste. Não mesclar/implantar uma configuração de teste como produção.
3. Implementar e revisar a alternativa gratuita de verificação de senhas comprometidas, incluindo cadastro, alteração de senha, tratamento de falhas e proteção contra bypass; só então executar testes com conta de teste.
4. Realizar teste ponta a ponta do cadastro/login, aprovação manual de revendedor, permissões dos quatro níveis, área do cliente, criação de pedido e histórico/status.
5. Executar novamente a bateria de testes Stripe de cartão e Pix e confirmar os webhooks, incluindo pagamento Pix assíncrono e eventos duplicados.
6. Revisar avisos do Supabase/RLS sem criar políticas públicas indiscriminadamente; confirmar que tabelas internas continuam acessíveis somente pelos caminhos autorizados.
7. Confirmar o comportamento real da publicação GitHub Pages e do Supabase após cada mudança. Separar sempre o que está no código, o que foi mesclado, o que foi implantado e o que foi testado.
8. Antes de produção: restaurar preços comerciais, revisar chaves e webhook live, verificar segredos, permissões, logs e cenários de falha. Nenhuma chave privada, `service_role` ou segredo de webhook deve ir para o front-end ou para o repositório público.

### Critério de conclusão

O projeto só deve ser marcado como pronto para produção depois que os PRs relevantes forem revisados/mesclados, as mudanças necessárias forem implantadas no ambiente correto, os testes autenticados e de pagamento forem concluídos, e os avisos de segurança tiverem uma decisão documentada. Até lá, itens acima permanecem em desenvolvimento ou validação, conforme indicado.


---

## Atualização de navegação e layout — 26/10/2026

### Alterações concluídas
- Restaurado o comportamento visual original de seis páginas ao remover a referência à folha compartilhada `sanba-theme.css`, que estava interferindo nos estilos próprios dessas páginas:
  - `kit-divulgacao-online.html`
  - `kit-divulgacao.html`
  - `novas-receitas.html`
  - `pedidos-revendedores.html`
  - `planilha-lucro.html`
  - `revendedor.html`
- Os estilos próprios e as referências de favicon existentes foram preservados.
- Adicionado à `cliente.html` um link para **Kit de Divulgação Online**, que existia no repositório mas não estava ligado à navegação identificada.
- Revisadas 13 páginas HTML e 103 referências locais de `href`/`src`: não foram encontrados caminhos locais ausentes na verificação estática.
- Os commits das correções foram enviados à branch principal; a última alteração registrada nesta sequência foi `cae087b44c176ea71e3ee95b7ae33654a31ccb41`.

### Limites da verificação
- A verificação de caminhos e referências foi estática. Ainda não foi concluído um teste visual página por página em celular e computador.
- A existência de links locais válidos não garante que todos os botões, formulários, autenticação, permissões ou chamadas ao Supabase estejam funcionando em tempo real.
- A página principal `index.html` não foi modificada nesta correção.

### Próximas atualizações — ordem recomendada
1. **Teste visual das páginas restauradas:** abrir as seis páginas em celular e computador, verificar responsividade, cores, espaçamento, navegação e eventuais estilos quebrados.
2. **Teste de navegação completa:** percorrer os links entre Área do Cliente, Kit de Divulgação Online, kit tradicional, calculadora, planilha de lucro, pedidos, convites, aprovações e painel do revendedor; identificar páginas que ainda não têm entrada clara no fluxo.
3. **Teste funcional com conta de teste:** verificar login, sessão, permissões por nível, aprovação manual, criação/visualização de pedidos e tratamento de erros sem expor credenciais.
4. **Revisão de interface Sanba:** revisar separadamente o PR #2 da interface futurista; não declarar essa camada visual publicada até confirmar merge e publicação.
5. **Checkout Stripe:** manter o modo de teste e o preço temporário de R$ 1 restritos ao ambiente de testes; confirmar Pix/cartão, webhooks e liberação do plano antes de qualquer decisão de produção.
6. **Segurança e Supabase:** avaliar a proteção contra senhas comprometidas e os avisos de RLS com cuidado, sem criar políticas públicas indiscriminadas.
7. **Atualizar este relatório a cada lote de alterações**, registrando data, arquivos modificados, commits, testes realmente executados e pendências restantes.

### Estado resumido em 26/10/2026
- **Concluído:** restauração dos estilos originais das seis páginas e inclusão do link do Kit de Divulgação Online na Área do Cliente.
- **Verificado estaticamente:** 13 páginas e 103 referências locais, sem caminhos locais ausentes na checagem.
- **Pendente:** teste visual em dispositivos, validação dos fluxos interativos e confirmação ponta a ponta das funções autenticadas.
- **Regra de trabalho:** distinguir sempre alterações no código, commits enviados, publicação do site, implantação de funções e testes práticos; não marcar uma etapa como concluída sem evidência correspondente.


---

## Bateria de testes do conversor — 26/10/2026

### Verificações realizadas nesta etapa
Foi feita uma revisão direta do código atual de `index.html`, incluindo as rotinas `num`, `arredondarParaCima`, `calcC`, `calcR`, `isIdValid` e `wpp`. Também foram calculados casos de referência usando as tarifas atualmente declaradas no código. **Isto é uma verificação de código e de cálculos; não equivale a executar o site em um Android físico ou em um navegador desktop.**

### Casos de cálculo conferidos por referência
Tarifas atualmente codificadas: 1.500 moedas = R$ 6,00; US$ 0,99; ou Bs 1.450,00. O mínimo é 1.000 moedas.

| Caso | Resultado esperado pelo código | Avaliação |
|---|---:|---|
| 1.500 moedas em BRL | R$ 6,00 | Coerente com a tarifa configurada |
| 1.500 moedas em USD | US$ 0,99 | Coerente com a tarifa configurada |
| 1.500 moedas em VES | Bs 1.450,00 | Coerente com a tarifa configurada |
| Mínimo de 1.000 moedas em BRL | R$ 4,00 | Coerente com arredondamento monetário |
| Mínimo de 1.000 moedas em USD | US$ 0,66 | Coerente com arredondamento monetário |
| Mínimo de 1.000 moedas em VES | Bs 966,67 | Arredondado para cima a duas casas |
| ID com 7 dígitos | Não libera o link de compra | Validação prevista no código |
| ID com 8 dígitos não zerados | Aceito quanto ao formato | Não comprova que o ID exista no Sanba |
| ID `00000000` | Rejeitado | Validação prevista no código |
| Quantidade inferior a 1.000 | Mostra aviso de mínimo | Validação prevista no código |
| Quantidade fracionária | Mostra aviso de quantidade inteira | A entrada também é sanitizada para dígitos |
| Link de WhatsApp | Montado com `https://wa.me/` e texto codificado | Construção conferida no código; não foi aberta uma conversa real |

### Itens que ainda exigem teste real no navegador
- [ ] Android físico, preferencialmente Chrome: layout, teclado numérico, troca de moeda, cálculo, copiar resumo e abertura do WhatsApp.
- [ ] Desktop: Chrome/Edge/Firefox, larguras diferentes, abas de cálculo, formatação e links.
- [ ] Abrir cada link `wa.me` com um ID de teste válido e conferir destinatário, texto, moeda, quantidade e valor, sem enviar mensagem nem efetuar pagamento.
- [ ] Testar mudança de moeda durante um cálculo e confirmar que os valores e o texto do WhatsApp são atualizados.
- [ ] Testar orçamento abaixo do mínimo, campos vazios, pontuação decimal e separadores brasileiros (`1.234,56`).
- [ ] Confirmar em ambiente real a disponibilidade dos recursos externos e a publicação atual do GitHub Pages.

### Limitação operacional registrada
Nesta sessão não havia um navegador conectado com capacidade de navegar/interagir nem acesso de rede para abrir a publicação. Por isso, não afirmo que os testes físicos Android/desktop, a abertura externa do WhatsApp ou a publicação ao vivo tenham sido concluídos. Nenhuma compra, mensagem ou pagamento real foi iniciado.

### Próxima ação
Executar a matriz pendente em dispositivos/navegadores reais e registrar evidências e resultados antes de declarar o conversor concluído. Os preços são referências configuradas no código, não uma cotação cambial ao vivo; devem ser confirmados pelo operador antes do pagamento.


---

## Atualização de validação numérica e testes automatizados — 26/10/2026

### Alterações feitas
- Atualizada a função `num()` em `index.html` para validar melhor números com separadores brasileiros e rejeitar formatos malformados, como `1,2,3`, `12.34,56` e `1.234.56`, em vez de interpretá-los parcialmente.
- Atualizado o cálculo **Valor → Moedas** para exibir uma mensagem explícita quando a entrada não for um número válido ou quando o valor for zero/negativo.
- Criada a página `testes-conversor.html`, que carrega a página principal em um iframe e executa verificações contra as funções reais da aplicação: parsing numérico, preços configurados, arredondamento, validação de ID, cálculos nos dois sentidos e estrutura dos links de WhatsApp.
- A página de testes inspeciona os links sem clicar neles; não envia mensagens nem inicia pagamentos.

### Como executar
1. Abra https://nandobrtv.github.io/Conversor-de-moedas/testes-conversor.html
2. Aguarde o carregamento da página principal dentro do teste.
3. Confira a quantidade de testes aprovados e os casos individuais.
4. Repita no Chrome para Android e em um navegador desktop.
5. Se algum caso falhar, registre o nome do teste, o navegador e a mensagem apresentada antes de corrigir.

### Estado dos testes
- **Implementado no repositório:** parser mais rigoroso, validação explícita de valores inválidos e página de testes automatizados.
- **Ainda não executado por esta sessão:** a bateria dentro da página publicada, porque o acesso de navegação externa necessário para executar o JavaScript no site não estava disponível nesta sessão.
- **Ainda requer aparelho/navegador real:** visual responsivo, teclado, foco, rolagem, comportamento ao abrir WhatsApp, confirmação do número destinatário e comparação visual Android/desktop.
- Os testes automatizados conferem a construção dos links; não clicam neles e não provam que a conta WhatsApp está acessível ou que o número é o destinatário correto.

### Arquivos
- `index.html`: validação numérica e mensagens de erro.
- `testes-conversor.html`: testes de regressão que podem ser executados no navegador.
- Este relatório: registro das alterações e dos limites da validação.

### Critério para concluir esta etapa
Executar a página de testes publicada e obter aprovação em todos os casos, depois percorrer visualmente o conversor em Android e desktop e verificar manualmente os links de WhatsApp sem enviar mensagem. Não registrar como teste real aquilo que não foi executado.


---

## Seletor de idioma automático — 26/10/2026

### Alterações registradas
- Adicionado um seletor com ícone de globo no canto superior esquerdo da página principal.
- Idiomas disponíveis: Português, English e Español, além da opção Automático.
- Em Automático, o site usa o idioma preferido informado pelo navegador (navigator.language / navigator.languages): espanhol para navegadores em espanhol, inglês para navegadores em inglês e português como padrão para os demais.
- A escolha manual fica salva no armazenamento local deste navegador; o visitante pode voltar para Automático a qualquer momento.
- Incluídas traduções para os principais textos estáticos da calculadora, navegação, seleção de moeda, validações visíveis, ações de cálculo e avisos principais.
- O idioma declarado no documento (lang) é atualizado para apoiar acessibilidade e leitores de tela.

### Limites e testes pendentes
- A tradução implementada cobre os textos estáticos incluídos no dicionário da interface principal. Mensagens geradas dinamicamente por outras rotinas, conteúdos extensos dos relatórios e algumas informações auxiliares podem continuar no idioma original; a cobertura deve ser ampliada após revisão visual.
- A detecção usa o idioma configurado no navegador, não GPS nem localização física exata. Isso evita solicitar acesso à localização do visitante.
- Alteração gravada no index.html pelo commit a92f3c59f685036a53c7761803b6de16d56ca83e.
- Ainda falta abrir a publicação em navegador real, conferir a posição do seletor em Android e desktop, trocar manualmente entre os três idiomas e confirmar que a preferência persiste ao recarregar a página. Não registrar esses testes como concluídos até executá-los.


---

## Tradução compartilhada em todas as páginas — 26/10/2026

### Alterações registradas
- Criado o arquivo compartilhado `idiomas.js`, que exibe o seletor de idioma no canto superior esquerdo em todas as páginas HTML do repositório.
- Integrado o serviço Google Website Translator para traduzir a página completa, incluindo textos e conteúdos que não estavam no dicionário limitado da página principal.
- Aplicado o seletor a: `index.html`, `cliente.html`, `revendedor.html`, `admin-pedidos.html`, `aprovacoes-revendedores.html`, `desenvolvedor.html`, `convites-revendedores.html`, `calculadora-precos.html`, `kit-divulgacao.html`, `novas-receitas.html`, `pedidos-revendedores.html`, `planilha-lucro.html`, `kit-divulgacao-online.html` e `testes-conversor.html`.
- A escolha Português/English/Español ou Automático é compartilhada entre as páginas através de `localStorage` e do cookie de tradução. Em Automático, a língua preferida do navegador escolhe espanhol, inglês ou português como padrão.
- Ajustada a Content Security Policy nas páginas que a utilizam para permitir os recursos necessários do tradutor.

### Privacidade, dependências e limitações
- A tradução integral depende de um serviço externo do Google e de conexão com a internet. O conteúdo da página é processado pelo serviço de tradução; isso deve ser considerado antes de inserir informações pessoais ou privadas. Páginas autenticadas também recebem o seletor, mas não foram testadas com sessão de usuário.
- O serviço pode falhar por bloqueadores, restrições de rede ou mudanças do Google; nesses casos a página original continua disponível, mas pode não ser traduzida.
- Foi feita verificação estática de que as 14 páginas HTML carregam `idiomas.js` e que o seletor antigo exclusivo da página principal foi removido. Ainda falta testar a tradução real, a persistência e a navegação entre páginas em navegador Android e desktop; não registrar esses testes como concluídos até executá-los.
- Arquivo compartilhado criado no commit `98c061361c9f43a12532346682ef99ba9dd7b316`.


## Correção do seletor de idioma global — 26/10/2026
- O seletor visual agora aparece somente na página principal (index.html), para evitar que o menu fique repetido em todas as páginas.
- A escolha fica guardada na preferência sanba_language e no cookie googtrans; o script partilhado idiomas.js continua carregado nas páginas internas para aplicar o idioma escolhido ao navegar.
- Foram ajustados os cookies para os caminhos raiz e /Conversor-de-moedas/, com limpeza dos dois caminhos ao selecionar português.
- Idiomas disponíveis: automático, português, inglês e espanhol.
- Limitação importante: a tradução é fornecida pelo Google Website Translator e depende de ligação externa; não foi possível confirmar o resultado visual em navegador real nesta execução. É necessário testar a página publicada em inglês/espanhol, navegar para uma página interna e confirmar que o idioma se mantém.


## Revisão de estabilidade — 01/11/2026

### Estado do repositório e publicação
- Branch principal verificada: `main`, commit `f94758bc8084eea872af3d634b39567ef801f5bc`.
- GitHub Actions no commit principal: `Quality checks` e `pages build and deployment` concluídos com sucesso em 29/10/2026 (runs 40914431398 e 40914430553).
- A revisão das 13 páginas operacionais confirmou que todas incluem `idiomas.js`; os links HTML locais encontrados apontam para arquivos existentes. Isso é verificação estática, não teste visual do Google Translate em navegador.
- Foram identificados três PRs ainda abertos (#1 Stripe em modo de teste/preço temporário, #2 atualização visual antiga e #3 serviço auxiliar de verificação de senhas). Nenhum foi mesclado nesta revisão; #1 e #3 envolvem pagamento/segurança e exigem validação específica.

### Supabase — leitura do projeto ativo
- Projeto `conversor-sanba` (`kllewmcyvjltfzqxnmyz`) está `ACTIVE_HEALTHY`.
- RLS está habilitado nas tabelas consultadas. As tabelas `bot_rate_limits`, `reseller_invites` e `revenue_orders` aparecem sem políticas; permanecem intencionalmente sem acesso direto do cliente e são operadas por Edge Functions com credenciais de servidor. Não foram criadas políticas permissivas.
- O Advisor de segurança continua apontando a proteção de senhas vazadas do Supabase Auth desativada. A configuração ainda precisa ser ativada no painel Auth e validada com uma conta de teste.
- O Advisor de performance identificou falta de índice em `product_entitlements.source_order_id`. Foi preparada nesta branch uma migração aditiva e idempotente para criar esse índice; nenhum dado ou permissão é removido.
- Índices marcados como não utilizados não foram removidos, pois a observação isolada não comprova que sejam dispensáveis.

### Stripe — alerta que bloqueia a declaração de conclusão
- As Edge Functions implantadas `create-stripe-plan-checkout` (v10), `create-stripe-product-checkout` (v4) e `verify-product-payment` (v1) exigem chave `sk_live_`; não foram feitas chamadas de checkout nem cobranças nesta revisão.
- A versão implantada de `create-stripe-plan-checkout` difere do arquivo em `main`: o checkout Ouro está configurado em R$ 1,00 e o Diamante em R$ 49,90. Se o segredo do Supabase for uma chave live, a função pode criar um checkout real pelo valor temporário de R$ 1,00. O valor efetivo do segredo não foi lido nem alterado.
- O arquivo do repositório em `main` mantém Ouro em R$ 9,90 e Diamante em R$ 49,90, mas também aceita somente `sk_live_`. Há, portanto, divergência entre código versionado e função implantada. Não foi feita alteração de pagamento nem implantação de função nesta revisão.
- O webhook Stripe implantado valida a assinatura, o estado pago, o pedido, o usuário, a sessão, a moeda e o valor; ainda requer teste de ponta a ponta com credenciais de teste e eventos duplicados/assíncronos antes de qualquer liberação comercial.

### Alterações desta branch
- Adicionado `tests/navigation-and-language.test.js` para verificar as 13 páginas operacionais, a persistência do idioma, a existência dos links internos e as permissões CSP necessárias ao tradutor.
- Adicionada a migração `20261101225000_add_product_entitlements_source_order_index.sql`, somente com `CREATE INDEX IF NOT EXISTS`.
- CI, aplicação da migração e QA visual/funcional ainda pendentes no momento desta anotação. Nenhuma mudança foi publicada no site nem implantada no Supabase nesta etapa.

### Pendências essenciais
1. Resolver a divergência entre Stripe implantado e código do GitHub; manter checkout bloqueado para testes até confirmar explicitamente o ambiente e os preços. Não usar chave live nem executar cobrança real durante QA.
2. Ativar a proteção de senhas vazadas do Supabase Auth e validar em conta de teste.
3. Executar QA real em Android e desktop: seleção de idioma na página inicial e persistência nas 13 páginas, navegação, login/logout, pedidos, convites/aprovações e níveis Comum/Ouro/Diamante.
4. Executar checkout somente com chave e webhook de teste, verificando Pix/cartão, cancelamento, evento duplicado, valor divergente e liberação de entitlement; sem transações reais.
5. Conferir a configuração publicada de GitHub Pages e testar cada rota no navegador. A ferramenta de navegação desta revisão não conseguiu abrir as URLs publicadas, então o teste visual externo permanece pendente.

**Estado:** o projeto está publicado e os checks existentes estão verdes, mas ainda não está certificado como completo ou estável para produção. Os riscos de Stripe, a proteção de senha desativada e os testes de navegador/autenticação/pedidos continuam bloqueadores.


## Fechamento da revisão de 01/11/2026

### O que foi concluído e publicado
- PR #14 (`QA de navegação/idiomas e índice de entitlements`) foi mesclada por squash no commit `261f6f35186f04434a63585ca2698e3a492aeddf`.
- O novo conjunto de testes estáticos passou no CI da PR (run `41359370758`) e novamente em `main` (run `41359403408`): `npm test` e `npm run check:js` concluídos com sucesso.
- GitHub Pages publicou a atualização de `main`; o workflow `pages build and deployment` terminou com sucesso (run `41359402888`).
- A migração aditiva `add_product_entitlements_source_order_index` foi aplicada com sucesso no projeto Supabase. A consulta confirmou o índice `product_entitlements_source_order_id_idx`; o Advisor deixou de apontar a chave estrangeira sem índice. O aviso de índice ainda não utilizado inclui esse índice recém-criado e foi mantido, sem remoção de índices existentes.
- Não houve alteração de HTML/layout, autenticação, preços no código, checkout, webhook, segredos ou permissões RLS. Nenhum checkout foi criado e nenhuma cobrança foi realizada.

### Achado adicional de autorização no fluxo de planos
- A função implantada `create-stripe-plan-checkout` consulta apenas `membership_tier` e aceita o estado `common`, sem exigir `reseller_application_status = approved` e `access_status = active`.
- O webhook `stripe-revenue-webhook` repete a verificação apenas por `membership_tier` e, após o pagamento, altera o perfil para Ouro/Diamante e `access_status = active`.
- Isso pode permitir que uma conta Comum sem aprovação manual compre um plano e contorne a etapa de aprovação descrita no guia Supabase. O controle precisa ser aplicado tanto na criação do checkout quanto no webhook, e testado com contas Comum pendente, revendedor aprovado e Desenvolvedor. Não foi alterado nesta revisão por envolver autorização e pagamento.

### Estado final deste ciclo
- Código de navegação/idiomas e índice: alterado, testado pelo CI e publicado.
- Banco: migração aditiva aplicada; sem exclusão ou alteração de dados/permissões.
- Supabase Auth: proteção contra senhas vazadas continua desativada (pendente de configuração no painel).
- Stripe: permanece bloqueador. A função implantada ainda exige `sk_live_` e cobra R$ 1,00 no Ouro, enquanto o arquivo de `main` indica R$ 9,90; o segredo não foi consultado, então não é possível afirmar se há chave live configurada. Checkout de produtos e verificação também exigem `sk_live_`. A PR #1 cobre somente parte do fluxo e não deve ser mesclada como solução completa.
- PRs #1, #2 e #3 continuam abertas e não foram mescladas: #1 envolve checkout/preço temporário; #2 é atualização visual sem QA de navegador; #3 é serviço auxiliar de senha ainda sem integração efetiva ao Auth.
- QA visual em Android/desktop, tradução real em inglês/espanhol, login/logout, recuperação de sessão, pedidos, convites/aprovações e níveis ainda não foram executados em navegador. O workflow de publicação passou, mas o navegador de verificação não conseguiu abrir as URLs públicas nesta execução.

**Conclusão:** o repositório e a publicação passaram nos testes automatizados deste ciclo, mas o site não deve ser declarado completo ou pronto para produção. Os bloqueadores prioritários são a divergência e o modo live do Stripe, a falta de validação da aprovação de revendedor no checkout/webhook, a proteção de senha vazada desativada e o QA funcional/visual real.


## Revisão de estabilidade — 15/11/2026

### Estado do GitHub
- Branch principal: main, commit-base 2c16c6629f4754b8a54f378609d41a92cbb2034c.
- PR #14 está mesclada. PR #15 (idiomas) e PR #16 (hardening de segurança/pagamentos) continuam abertas em draft; nenhuma foi mesclada nesta revisão.
- PR #15: CI do commit dc61dc3eef3a83aafa41fccf47d486420926e587 aprovado no run 63. O seletor continua previsto apenas na página principal e o script compartilhado é carregado nas 13 páginas, mas a tradução visual real ainda não foi testada.
- PR #16: CI do commit 023003bd35d8c863ac0dabffe966f94bb9cd85a1 aprovado no run 66 antes dos testes adicionais desta revisão. Foram adicionados três testes de regressão em tests/security-hardening.test.js no commit b6cc8d0ea853a6532b742fc7243d99774d5d581d; depois, o plano de segurança recebeu esta revisão no commit e5b9d922f74604f1cd117c39de50964a6efa7e7a. O CI dos commits novos ainda precisa ser confirmado.

### Alterações efetivamente realizadas nesta revisão
- Somente na branch security/hardening-2026-11-10: adicionados testes estáticos de consistência STRIPE_MODE/sk_test_/sk_live_, rejeição de replay de pedidos cancelados/revertidos e alinhamento do arredondamento de recargas com as permissões de atualização previstas na migração.
- Atualizado docs/SECURITY-HARDENING-2026-11-10.md com achados de produção, limitações e critérios de homologação.
- Nenhuma alteração funcional foi aplicada em main. Não houve merge, deploy, migração, alteração de RLS, leitura ou alteração de segredos, criação de checkout ou cobrança.

### Supabase — estado observado em 15/11/2026
- Projeto conversor-sanba: ACTIVE_HEALTHY.
- Última migração registrada: 20261101225353. As migrações de 10/11 propostas na PR #16 não foram aplicadas.
- Bucket premium-content não existe; get-premium-content não está implantada.
- Security Advisor: três tabelas com RLS habilitado e sem políticas (bot_rate_limits, reseller_invites, revenue_orders), nível INFO; o padrão é negar acesso direto a clientes e o uso atual é por Edge Functions privilegiadas. Não adicionar políticas amplas.
- Security Advisor: proteção contra senhas vazadas do Supabase Auth desativada (WARN). A verificação HIBP da PR #16 no cliente/serviço auxiliar não impede chamadas diretas à API de Auth.
- Performance Advisor: sete índices não utilizados (INFO). Nenhum índice foi removido.

### Divergências e riscos de produção confirmados
- create-stripe-plan-checkout implantada v10 ainda exige sk_live_ e define Plano Ouro em R$ 1,00; a branch de hardening propõe R$ 9,90 e STRIPE_MODE explícito. Não alterar a chave nem implantar até homologação.
- create-stripe-product-checkout v4 e verify-product-payment v1 também exigem sk_live_. stripe-revenue-webhook v11 ainda não contém tratamento de charge.refunded/charge.dispute.created.
- create-checkout v9 e mercadopago-webhook v8 implantadas ainda não repetem a verificação de reseller_application_status aprovada presente na branch #16.
- A idempotência proposta ainda não impede submissões duplicadas: o checkout de plano cria novo ID de pedido por requisição e usa esse ID na chave; o checkout de produto não envia Idempotency-Key. Os dois permitem até três tentativas pendentes recentes. Exigir deduplicação estável/reuso de sessão antes de liberar checkout de teste amplo.
- A função implantada manage-revenue-orders v8 aceita pedidos manuais whatsapp_manual para planilha_lucro e kit_divulgacao, mas não cria product_entitlements ao marcar o pedido como payment_confirmed/delivered. O novo gate privado exige entitlement ativo, pedido pago e payment_provider=stripe. O fluxo manual não libera os arquivos privados; decidir se esses produtos devem deixar de aceitar pedido manual ou se a função será versionada e ajustada com concessão restrita ao Desenvolvedor. A função implantada não possui fonte correspondente no caminho supabase/functions/manage-revenue-orders/index.ts do GitHub.

### Testes e publicação
- CI dos commits-base de PR #15 e PR #16: sucesso nos runs 63 e 66, respectivamente.
- Testes adicionais da PR #16 foram gravados, mas ainda aguardam execução do CI após os commits b6cc8d0 e e5b9d92.
- QA visual real em Android/desktop e tradução nas 13 páginas: pendente; o navegador de verificação não conseguiu acessar o GitHub Pages nesta execução.
- Cadastro/login/logout/recuperação de sessão, pedidos, níveis de revendedor, Stripe test, Pix assíncrono, reembolso/disputa e entrega privada: pendentes de testes em homologação.
- Nenhuma alteração foi publicada no GitHub Pages ou implantada no Supabase nesta revisão.

**Conclusão:** manter PR #15 e PR #16 em draft. Não declarar o site completo. Antes de qualquer merge/deploy de segurança/pagamentos, resolver a deduplicação de checkout, decidir o fluxo de pedidos manuais, ativar a proteção nativa de senhas vazadas e executar homologação com STRIPE_MODE=test e sk_test_, sem cobrança real.


### Aditamento da revisão — 15/11/2026, 19:20 (horário local)
- Os runs 67 e 68 do PR #16 falharam em 2 dos 26 testes, ambos por asserções novas excessivamente específicas: o padrão da checagem de prefixo de sessão Stripe não correspondia à formatação real do arquivo e o cálculo de arredondamento foi procurado em index.html, embora tenha sido externalizado para conversor-app.js. Não foi detectada falha de execução no código de produção nesses dois casos.
- Corrigi os testes para refletir o código real no commit 9ab092fcd3efe91899a7c3e2c831e6a200a010fb. O resultado do CI para esse commit ainda não foi disponibilizado nesta revisão; manter como pendente até aparecer sucesso.
- PR #1 foi convertida para draft porque altera somente a criação do checkout de plano, não fecha o ciclo com verificação/webhook e mantém preço temporário de R$ 1,00. Não foi mesclada nem implantada.
- Foi registrado comentário de revisão na PR #16 (review 5913221216) com os bloqueadores de idempotência, compatibilidade do pedido manual com conteúdo privado, proteção nativa de senha vazada e homologação. A PR #16 continua draft.


### Aditamento final deste ciclo — 15/11/2026
- PR #16: o limite máximo de 10.000.000 moedas do gatilho SQL foi alinhado no cliente (conversor-app.js) para as duas formas de cálculo e para copiar os resultados. Foi acrescentado teste de paridade do limite e dos preços BRL/USD/VES.
- PR #16: commit de testes c365c6335b94870817994121c41c46ef88e41677 passou no run 75 com 27/27 testes e verificação de sintaxe JavaScript; a atualização documental subsequente 852f87a0fd34968652e8758e8aed914553240e15 também passou no run 76. A PR permanece draft e não foi mesclada/implantada.
- PR #15: acrescentado teste para conferir que as 13 páginas operacionais carregam o controlador compartilhado idiomas.js. A verificação estática direta confirmou esse script nas 13 páginas do repositório. O commit a3e6e40fcbdd4b8ef7e27c132ea5822bffc90018 ainda não apresentou execução de CI nesta revisão; o run 63 aprovado pertence ao commit anterior. A tradução real em inglês/espanhol continua sem QA visual em navegador.
- PR #1 foi convertida para draft para impedir merge acidental de uma alteração isolada de checkout com preço temporário de R$ 1,00, sem validação conjunta de webhook e verificação.
- A revisão formal da PR #16 permanece como comentário, não aprovação. Nenhuma cobrança, migração, deploy, alteração de segredo ou merge foi realizado.

**Próximo passo:** resolver a deduplicação de checkout e a compatibilidade de pedidos manuais com conteúdo privado; depois ativar a proteção nativa de senhas vazadas e executar homologação completa com Stripe test/Pix, autenticação, pedidos, níveis e QA visual das 13 páginas antes de qualquer merge ou implantação.


### Nota de verificação operacional — 15/11/2026
- Os registros de CI 67/68/70/72 citados nos aditamentos intermediários foram falhas dos novos testes estáticos; os padrões foram corrigidos. O resultado final relevante da branch #16 é o run 75 (27/27) e o run 76 (documentação), ambos aprovados.
- A saúde do serviço auxiliar conversor-sanba-protection no Render não foi confirmada neste ciclo: a listagem de workspaces exige seleção interativa, indisponível nesta execução não interativa. O endpoint /health não foi chamado.


### Revisão de continuidade — 22/11/2026
- Estado do GitHub conferido diretamente: branch principal `main`, commit mais recente `83432b158dfd580871ae27a59e186f8144844751`. Os workflows `Quality checks` e `pages build and deployment` desse commit concluíram com sucesso em 15/11/2026 (runs [43769253308](https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/43769253308) e [43769252994](https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/43769252994)). Isso confirma CI e build do Pages, não QA visual no navegador.
- PRs abertas observadas: #1 (draft, checkout Stripe de teste isolado), #15 (draft, idioma; `mergeable=false`), #16 (draft, hardening; `mergeable=true`). PR #14 está fechada/mesclada. Nenhuma PR de pagamento/segurança foi mesclada nesta revisão.
- A auditoria dos 13 HTMLs confirmou uma referência a `idiomas.js` em cada página operacional e CSP compatível com os domínios do Google Translate nas páginas que definem CSP. Isso comprova carregamento do controlador, não a tradução efetiva do conteúdo.
- A PR #15 mantém uma mudança útil e restrita: não carregar Google Website Translator quando o idioma efetivo é português; carregar o serviço apenas para inglês/espanhol. A PR estava baseada em commit antigo e marcada como não mesclável no momento da consulta. Para evitar tocar em autenticação/pagamentos ou tentar mesclar uma branch conflitante, foi criada a branch de continuidade `maintenance/language-controller-qa-20261122` a partir do `main`, reaplicando apenas `idiomas.js` e os testes de idioma.
- Nesta branch foram adicionados testes de regressão para percorrer as 13 páginas: exatamente um controlador compartilhado, seletor apenas na página principal, português sem carregar serviço externo e inglês carregando um único tradutor com cookie persistido. Esses testes são simulações de inicialização e inspeção estática; não comprovam a tradução visual do Google nem navegação real.
- Supabase consultado em modo somente leitura em 22/11/2026: projeto `conversor-sanba` permanece `ACTIVE_HEALTHY`; histórico de migrações continua até `20261101225353_add_product_entitlements_source_order_index`. As duas migrações de 10/11 propostas na PR #16 não aparecem no histórico e não foram aplicadas.
- Security Advisor atualizado: três avisos INFO de RLS sem políticas próprias em `bot_rate_limits`, `reseller_invites` e `revenue_orders`; proteção nativa contra senhas vazadas continua desativada (WARN). Performance Advisor continua listando sete índices não utilizados (INFO); Health Advisor sem alertas. Nenhuma política, privilégio, dado, índice ou migração foi alterado.
- Funções Edge implantadas continuam nas versões observadas anteriormente: `create-stripe-plan-checkout` v10, `create-stripe-product-checkout` v4, `verify-product-payment` v1, `stripe-revenue-webhook` v11, `create-checkout` v9, `mercadopago-webhook` v8 e `manage-revenue-orders` v8.
- A leitura do código implantado confirmou que `manage-revenue-orders` ainda aceita `whatsapp_manual` e permite ao Desenvolvedor alterar o estado para `payment_confirmed`/`delivered`, mas não cria `product_entitlements`. O gate privado da PR #16 exige entitlement ativo e pedido confirmado por Stripe. A função implantada não tem fonte correspondente em `supabase/functions/manage-revenue-orders/index.ts` no repositório. Esse fluxo permanece incompatível e bloqueia o lançamento dos produtos digitais privados.
- O checkout Stripe implantado continua exigindo `sk_live_`; nenhum segredo foi lido ou alterado. Na PR #16, o checkout de planos cria novo pedido antes de gerar a chave `Idempotency-Key` derivada desse novo ID; cada repetição recebe ID diferente. O checkout de produto não envia `Idempotency-Key`. O limite de tentativas recentes é rate limit, não deduplicação. Não foram criadas sessões, cobranças ou alterações de pagamento.
- Nenhum QA visual/funcional em navegador foi possível nesta execução. Cadastro/login/logout, recuperação de sessão, pedidos reais de teste, convites/aprovação, níveis Comum/Ouro/Diamante/Desenvolvedor, tradução visual em inglês/espanhol, checkout Stripe test, Pix, webhook concorrente, reembolso/disputa e entrega privada continuam pendentes.
- Nesta revisão, as únicas alterações de código feitas foram na branch de continuidade de idioma; não houve alteração em `main`, publicação no Pages, deploy de Edge Function, migração, troca de chave ou mudança de permissão. O CI da nova PR ainda precisa executar antes de qualquer decisão de merge.

**Estado em 22/11/2026:** o repositório principal mantém os checks automatizados verdes, mas o site não está certificado como completo nem pronto para produção. Manter PRs #1 e #16 em draft; concluir QA real das 13 páginas e resolver idempotência e compatibilidade de pedidos manuais/licenças antes de qualquer liberação de pagamento/conteúdo privado.


### Resultado do CI da branch de continuidade — 22/11/2026
- A PR #17 foi aberta a partir do commit atual de `main` (`83432b158dfd580871ae27a59e186f8144844751`) para evitar a base antiga/conflictante da PR #15. A PR #17 permanece draft e, na última consulta, estava marcada como mergeable.
- O workflow `Quality checks` executou na PR #17, run [45077974866](https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/45077974866), e terminou com sucesso: setup Node 20, `npm test` e `npm run check:js` aprovados. Isso valida os testes automatizados da branch, não a tradução visual do Google em navegador real.
- Consulta SQL somente leitura em 22/11 confirmou que `anon` e `authenticated` não têm grants diretos para `bot_rate_limits`, `reseller_invites` e `revenue_orders`; as três continuam com RLS habilitado e sem políticas próprias (Advisor INFO). `recharge_orders` ainda concede UPDATE em nível de tabela a `authenticated`, limitado pela política RLS `Active developers can update recharge orders`; a restrição de colunas proposta na migração da PR #16 ainda não está aplicada. Não alterei grants nem políticas.
- `product_entitlements` tem grants de escrita para authenticated, mas a leitura das políticas mostra apenas a política de SELECT do próprio usuário; RLS continua bloqueando operações sem política de escrita. Não foram criadas permissões ou políticas adicionais.
- O site publicado não foi acessível pela ferramenta de navegação nesta execução. Não há evidência de teste visual, de tradução real, de login ou de checkout. Nenhum deploy do Pages ou do Supabase foi feito a partir da PR #17.


### Correção de status das PRs — 22/11/2026
- PR #15 foi encerrada sem merge em 22/11/2026 por estar baseada em commit antigo e ter sido substituída pela PR #17, que parte do `main` atual. O código da melhoria de idioma foi reaplicado na PR #17; a PR #17 permanece draft.
- PR #17: CI aprovado no run 45077974866 para o commit de código `ce34f28`. O commit posterior `eecb43a` alterou somente este relatório; não foi apresentado novo run para esse commit documental.
- A PR #16 permanece draft, sem merge/deploy. O código de checkout e hardening ainda requer correção de idempotência, alinhamento do fluxo manual com entitlements e homologação completa.


### Revisão de continuidade — 29/11/2026
- Estado do repositório consultado novamente pela API do GitHub. A branch `main` permanece no commit `83432b158dfd580871ae27a59e186f8144844751`; não houve novo commit na branch principal desde 15/11. O último build de GitHub Pages observado continua sendo o run [43769252994](https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/43769252994), concluído com sucesso em 15/11. Não há evidência de publicação posterior.
- PR #17 permanece aberta em draft, base `main`, head `c58d287f40e547c7f1a47a7ecf17eaba55bc52f2`, mergeable segundo o snapshot do GitHub. O workflow mais recente para esse head, [run 45078104064](https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/45078104064), terminou `success`. Os testes de tradução continuam simulando DOM/cookies e verificando presença do controlador nas 13 páginas; não executam o tradutor Google real, não validam conteúdo dinâmico e não equivalem a QA visual em Android/desktop.
- PR #16 continua aberta em draft e sem merge. O diff é extenso (32 arquivos) e declara dependências operacionais para homologação, bucket privado e Stripe em modo teste. Não foi mesclada nem implantada.
- O projeto Supabase `conversor-sanba` foi consultado em modo somente leitura e continua `ACTIVE_HEALTHY`, região `us-east-1`. Health Advisor retornou zero alertas. Security Advisor ainda retorna três avisos INFO de RLS habilitado sem políticas próprias (`bot_rate_limits`, `reseller_invites`, `revenue_orders`) e um WARN de proteção nativa contra senhas vazadas desativada. Não alterei configurações, políticas, privilégios ou dados.
- O histórico de migrações do banco continua terminando em `20261101225353_add_product_entitlements_source_order_index`. As migrações propostas pela PR #16 não aparecem como aplicadas. Nenhuma migration foi executada neste ciclo.
- Lista atual de Edge Functions ativas consultada: `create-stripe-product-checkout` v4, `stripe-revenue-webhook` v11, `manage-customer-orders` v9, `create-checkout` v9, `download-kit-divulgacao` v2, `mercadopago-webhook` v8, `login-by-username` v15, `verify-product-payment` v1, `create-customer-order` v11, `create-stripe-plan-checkout` v10, `manage-revenue-orders` v8, `manage-developer-console` v6 e `manage-reseller-invites` v6. Todas retornaram status ACTIVE; isso não comprova o comportamento funcional nem a segurança de cada rota.
- Reconfirmei no código versionado que existe fonte para checkout Stripe e webhook, mas não há `supabase/functions/manage-revenue-orders/index.ts` em `main`. A função ativa `manage-revenue-orders` v8 continua, portanto, sem fonte correspondente versionada no caminho convencional do repositório. Essa divergência reduz a reprodutibilidade de auditoria e precisa ser resolvida antes de alterar o fluxo manual.
- A tentativa de abrir o site publicado pelo navegador de pesquisa não teve acesso à URL. Também não foi possível clonar o repositório no ambiente local por falha de resolução de `github.com`. Por isso, não foi executado Playwright/browser real nem repetido localmente `npm test` nesta sessão; os resultados de CI foram consultados diretamente no GitHub.
- Nenhuma cobrança, sessão de checkout, pedido, migração, deploy, troca de chave, mudança de permissão ou merge foi realizado neste ciclo. Nenhuma alteração de código foi necessária; apenas este registro de auditoria foi acrescentado à branch da PR #17.

**Estado em 29/11/2026:** manter PRs #16 e #17 em draft. O CI da PR #17 está verde, mas falta validação real do tradutor nas 13 páginas. No Supabase, habilitar a proteção nativa contra senhas vazadas exige uma mudança controlada no painel Auth. Antes de liberar os produtos privados, versionar e revisar a implementação ativa de `manage-revenue-orders` e reconciliar pedidos manuais com `product_entitlements`. Checkout segue bloqueado para produção até corrigir idempotência e homologar Stripe em modo test.

### Auditoria automatizada — 06/12/2026

#### Estado confirmado no GitHub
- Repositório público ativo; branch padrão `main`; último push observado em 29/11/2026 às 22:35 UTC.
- `main` permanece no commit `83432b158dfd580871ae27a59e186f8144844751` (15/11/2026). Não há commit novo em `main` desde essa revisão.
- PRs abertas confirmadas: #1 (Stripe de teste, draft), #16 (hardening de segurança/pagamentos, draft) e #17 (idiomas nas 13 páginas, draft). PR #17 aponta para `main` nesse SHA; PR #16 aponta para uma base anterior diferente, portanto requer atualização/revisão de divergências antes de qualquer avaliação de merge.
- PR #17 head: `3019ae7702721f66d3a3f8dff3ffa55c75c5730d`. O run mais recente observado para esse SHA é Quality checks #46318644688, concluído com sucesso em 29/11/2026. Isso confirma CI para o head atual da PR, não QA visual real.
- O último Pages build/deployment observado é o run #43769252994, sucesso em 15/11/2026, para o SHA de `main`. Não foi observado deploy posterior.

#### Arquivos e testes
- A árvore completa do repositório foi consultada. Estão presentes `idiomas.js`, `tests/navigation-and-language.test.js`, `package.json` e fontes de algumas Edge Functions de pedidos e Stripe.
- A PR #17 declara testes simulados para as 13 páginas e o CI do seu head atual está verde. Os testes não comprovam tradução visual do Google Translate, comportamento de elementos dinâmicos nem navegação real em Android/desktop.
- A árvore do repositório confirma fontes para `create-stripe-plan-checkout`, `create-stripe-product-checkout`, `stripe-revenue-webhook`, `create-customer-order` e `manage-customer-orders`. A função `manage-revenue-orders` continua sem fonte correspondente no caminho convencional informado nas revisões anteriores; não foi possível verificar sua implementação implantada nesta execução.

#### Bloqueadores mantidos — segurança e pagamentos
- PR #16 continua draft. Seu próprio texto exige homologação coordenada (backup, migrations em ambiente de teste, bucket privado e material de conteúdo, Edge Functions e secrets Stripe de teste) antes de merge/deploy. Não foi executada essa homologação.
- As últimas observações registradas no relatório sobre versões implantadas, chave `sk_live_`, preço divergente, ausência de tratamento completo de reembolso/disputa, deduplicação insuficiente e incompatibilidade entre pedidos manuais e `product_entitlements` não foram revalidadas no backend nesta execução. Devem ser tratadas como riscos previamente identificados ainda não liberados, não como uma nova inspeção de produção em 06/12.
- A proteção nativa contra senhas comprometidas e os avisos de RLS descritos na última consulta ao Supabase permanecem pendentes de confirmação atual. Nenhuma consulta ao Supabase foi executada nesta rodada; não se declara o estado atual do banco ou Auth.

#### Alterações desta rodada
- Atualizado este relatório na branch da PR #17 com o estado verificável do GitHub em 06/12/2026.
- Nenhuma alteração funcional, merge, deploy, migração, mudança de RLS/permissões, leitura ou alteração de secrets, criação de checkout ou cobrança foi realizada.

#### Próximo passo seguro
1. Em ambiente de homologação separado, reconciliar a base da PR #16 com o `main` atual e revisar o diff completo antes de novos testes.
2. Corrigir e provar deduplicação estável de checkout e definir o fluxo autorizado de pedidos manuais/licenças privadas.
3. Executar testes Stripe exclusivamente com `STRIPE_MODE=test` e `sk_test_`, cobrindo cartão, Pix assíncrono, webhook duplicado, valor/plano divergente, cancelamento, reembolso e disputa.
4. Confirmar no Supabase Auth a proteção contra senhas vazadas e testar RLS/UPDATE de `recharge_orders` sem ampliar privilégios.
5. Fazer QA visual real das 13 páginas em português, inglês e espanhol, incluindo conteúdo dinâmico, navegação e viewport Android/desktop.
6. Só então considerar tirar as PRs de draft. Não mesclar nem implantar mudanças de segurança/pagamento antes desses critérios.

**Conclusão em 06/12/2026:** a PR #17 tem CI aprovado no head atual, mas o site publicado continua no `main` de 15/11/2026. QA visual, autenticação ponta a ponta, pedidos, níveis, homologação de pagamentos e validação atual do Supabase continuam pendentes. O projeto não está certificado como completo ou pronto para produção.


### Auditoria de continuidade — 13/12/2026

#### Estado confirmado no GitHub
- Repositório `NANDOBRTV/Conversor-de-moedas` permanece público, ativo e com Pages habilitado. O último push informado pela API do repositório ocorreu em 06/12/2026 às 22:04 UTC. A branch padrão é `main`.
- PRs abertas confirmadas: #1 (draft), #16 (draft) e #17 (draft). As três estão abertas e o snapshot do GitHub indica mergeable=true; isso não é aprovação técnica nem autorização para merge.
- PR #17 tem head `283c077b2bf4d959f52f37e81e68a5eb184556b4`, base `main`, e seu run mais recente identificado é o Quality checks #83, concluído com sucesso em 06/12/2026: https://github.com/NANDOBRTV/Conversor-de-moedas/actions/runs/47707768584. Runs #81 e #82 também concluíram com sucesso. O run #83 valida o commit da branch, mas não executa QA visual real do Google Translate.
- PR #16 continua draft, head atualizado em 22/11/2026; PR #1 continua draft, última atualização observada em 15/11/2026. Não foi feito merge de nenhuma dessas PRs.
- O commit principal permanece `83432b158dfd580871ae27a59e186f8144844751`. O último workflow de Quality checks observado em `main` foi o run #78, sucesso em 15/11/2026. O último Pages build observado também é de 15/11/2026. O run #83 pertence à branch da PR #17, não à publicação principal.

#### Divergência importante identificada na PR #17
- A inspeção do diff atual da PR #17 mostrou que a diferença apresentada contra `main` contém apenas este relatório (81 linhas adicionadas). Não há diferença de código de `idiomas.js` ou dos testes no diff atual. Portanto, não é correto descrever a PR #17 como contendo uma nova correção funcional de tradução nesta data: o controlador compartilhado já está presente em `main`, e o head da PR não apresenta alteração funcional adicional contra a base.
- A existência de `idiomas.js` nas páginas e testes automatizados de inicialização não comprova tradução visual efetiva. Permanecem pendentes teste em navegador real, tradução de conteúdo dinâmico e navegação entre as 13 páginas em Android/desktop.

#### Auditoria funcional, pagamentos e segurança
- O histórico e o diff disponíveis nesta execução não fornecem nova evidência operacional do Supabase nem das versões atualmente implantadas das Edge Functions. Não afirmo que os estados/versões consultados em novembro continuam iguais em 13/12. O Supabase, RLS, grants, Auth e Render não foram consultados nesta execução; registrar como estado atual não verificado.
- Não houve nova homologação de cadastro/login/logout, recuperação de sessão, pedidos, convites, aprovação e níveis Comum/Ouro/Diamante/Desenvolvedor.
- Os bloqueadores documentados nas revisões anteriores — idempotência de checkout, proteção da aprovação de revendedor no checkout e webhook, divergência do fluxo manual com `product_entitlements`, proteção nativa contra senhas vazadas e homologação Stripe/Pix — não têm evidência de resolução nesta execução. Permanecem pendentes; não foram revalidados como estados operacionais atuais.
- Nenhuma cobrança, sessão de checkout, pedido, migração, deploy, alteração de segredo, permissão, política RLS ou merge foi executado nesta revisão.

#### Alterações e publicação desta rodada
- Atualizado este relatório na branch `maintenance/language-controller-qa-20261122` para registrar o estado verificado e corrigir a descrição excessiva do escopo atual da PR #17.
- Nenhum código funcional foi alterado nesta rodada. Nenhuma mudança foi publicada no GitHub Pages ou implantada no Supabase.

**Conclusão em 13/12/2026:** manter PRs #1, #16 e #17 sem merge. A PR #17 está verde no CI, porém seu diff atual é documental, não uma nova correção funcional. O próximo passo útil é executar QA real em navegador para idioma e navegação; em paralelo, reauditar o estado implantado do Supabase/Edge Functions e corrigir os bloqueadores de checkout/licenças em branches isoladas com testes e homologação exclusivamente em modo Stripe test. O site não está certificado como completo ou pronto para produção.


### Auditoria automatizada — 20/12/2026

**Estado do repositório e PRs**
- A branch main permanece no commit 83432b158dfd580871ae27a59e186f8144844751 (base observada nesta comparação).
- PRs abertas retornadas pela busca: #17 (idiomas), #16 (hardening) e #1 (checkout Stripe de teste). Nenhuma foi mesclada nesta auditoria.
- A comparação main...maintenance/language-controller-qa-20261122 retornou 9 commits à frente, 0 atrás, com 3 arquivos alterados: RELATORIO-REVISAO-CODIGO.md, idiomas.js e tests/translation-runtime.test.js. Portanto, ao contrário da nota anterior de 13/12, a branch #17 contém sim alterações funcionais no controlador e uma suíte de testes; a afirmação anterior de que a comparação continha somente documentação estava incorreta.

**Revisão do controlador de idioma**
- A versão da branch carrega o Google Translate apenas quando o idioma efetivo é inglês ou espanhol; em português limpa os cookies de tradução e não carrega o script externo.
- Inclui identificador no script para evitar carregamento duplicado e registra `data-translation-status=unavailable` em falha de carregamento.
- A suíte `tests/translation-runtime.test.js` testa o comportamento simulado de português, inglês, seleção de espanhol, detecção automática e a referência ao controlador nas 13 páginas.
- A comparação confirmou alteração em idiomas.js (+22/-7) e adição de 235 linhas de testes. Os testes são de ambiente simulado/estático; não demonstram tradução visual real do Google, nem cobertura de conteúdo carregado dinamicamente, autenticação ou navegação real.
- Foi conferido que as 13 páginas listadas carregam uma referência ao idiomas.js. As políticas CSP observadas nas páginas que possuem meta CSP incluem os domínios do Google Translate; quatro páginas não apresentaram meta CSP no trecho consultado. Não foi alterada nenhuma política nesta rodada.

**Segurança e pagamentos**
- As PRs #16 e #1 permanecem abertas em draft conforme estado retornado pela busca. Não foram mescladas nem implantadas.
- Nenhum checkout foi criado; nenhuma chave, segredo, permissão, dado ou migração foi alterado. A auditoria operacional do Supabase/Stripe não foi executada nesta rodada, portanto não se afirma estado atual de Edge Functions, credenciais ou banco.

**Alterações desta execução**
- Foi atualizado somente este relatório na branch de manutenção, para corrigir a descrição histórica da PR #17 e registrar os limites dos testes existentes.
- Não houve publicação no GitHub Pages nem alteração da branch main.

**Pendências**
1. Executar/confirmar CI para o head atual da PR #17 (o resultado histórico citado em notas anteriores não deve ser tratado como prova de CI do head atual sem consulta do SHA/run correspondente).
2. QA em navegador real nas 13 páginas, em português, inglês e espanhol, inclusive conteúdo dinâmico e navegação entre páginas.
3. Auditoria atualizada do Supabase: RLS, privilégios, Auth e Edge Functions implantadas.
4. Revisar idempotência de Stripe, aprovação de revendedor em checkout/webhook e fluxo de licenças para pedidos manuais.
5. Homologar Stripe exclusivamente com chaves de teste, sem cobrança real, antes de qualquer decisão de merge/deploy.

**Conclusão:** PR #17 contém código e testes novos, mas a validação de runtime do tradutor e os testes críticos de autenticação, pedidos, níveis de revendedor, segurança e pagamento continuam pendentes. O site não deve ser declarado completo.
