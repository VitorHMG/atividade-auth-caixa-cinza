# Testes de autenticação Supabase com Postman

Rascunho de entrega. Preencha os campos entre colchetes com dados da sua execução e adicione somente evidências reais. Nunca publique senha, chave secreta, access token ou refresh token.

## Introdução
Esta atividade documenta testes caixa cinza para autenticação por e-mail e senha no Supabase, executados no Postman Desktop.

**Aluno:** [SEU NOME]  
**Data da execução:** [AAAA-MM-DD]  
**Repositório público:** https://github.com/VitorHMG/atividade-auth-caixa-cinza

## Objetivo da Atividade
Configurar autenticação por e-mail no Supabase, enviar requisições HTTP pelo Postman, validar respostas e registrar os resultados observados.

## Configuração do Supabase
- **Projeto:** atividade-auth-caixa-cinza
- **URL do projeto:** https://xyufayiumaeugdydefjw.supabase.co
- **Método:** e-mail e senha
- **Usuário de teste criado em:** [DATA]
- **Criação do projeto:** criado na organização FoodExpress, região São Paulo (sa-east-1); estado ACTIVE_HEALTHY.
- **Criação/confirmação do usuário:** [DESCREVA O PROCESSO REAL]
- **Objetivo:** [DESCREVA]

A autenticação por e-mail é habilitada por padrão em projetos hospedados. Confira no painel se o provedor está ativo e veja se a confirmação de e-mail está ativa. O projeto foi provisionado pela integração Supabase; ainda falta criar o usuário de teste e capturar as evidências reais. Consulte a documentação oficial: https://supabase.com/docs/guides/auth/passwords

### Evidências do Supabase
Inclua capturas reais em prints/. Oculte chaves e credenciais:
- Projeto/painel: [arquivo]
- Provedor de e-mail: [arquivo]
- Usuário de teste: [arquivo]
- Credenciais com valores ocultos: [arquivo]
- Identificação do aluno: [arquivo]

## Configuração do Postman
- **Aplicativo/versão:** Postman Desktop [VERSÃO]
- **Workspace:** [NOME]
- **Environment:** [NOME]
- **Criação/configuração:** [DESCREVA]
- **Finalidade:** reutilizar configuração e credenciais localmente, sem gravá-las no repositório.
- **Uso:** selecionar o Environment e executar postman/supabase-auth.postman_collection.json.

| Variável | Descrição | Valor neste repositório |
|---|---|---|
| base_url | URL do projeto | https://xyufayiumaeugdydefjw.supabase.co |
| api_key | Chave pública adequada às chamadas de cliente | preencher apenas localmente |
| email | E-mail de teste | preencher apenas localmente |
| password | Senha de teste | preencher apenas localmente |

Importe postman/environment-template.json e preencha localmente a chave publicável (sb_publishable_...), o e-mail e a senha do usuário criado. A chave, o e-mail e a senha não devem ser enviados ao repositório. O arquivo environment-local.json pode ser criado localmente para guardar as variáveis e é ignorado pelo .gitignore.

## Configuração das Requisições
- **Método:** POST
- **Endpoint:** /auth/v1/token?grant_type=password
- **URL:** {{base_url}}/auth/v1/token?grant_type=password
- **Finalidade:** autenticar conta existente com e-mail e senha.

| Header | Valor |
|---|---|
| apikey | {{api_key}} |
| Authorization | Bearer {{api_key}} (exigido pelo enunciado; use a chave publicável ou a chave anon legada) |
| Content-Type | application/json |

Body do login válido:
{"email":"{{email}}","password":"{{password}}"}

Use uma chave publicável (sb_publishable_...) ou a chave legada anon. Nunca use a chave secreta sb_secret_... ou service_role. O gateway do Supabase aceita a chave publicável em apikey e também pode recebê-la como Bearer no Authorization para chamadas não autenticadas. A documentação da chamada de autenticação mostra apikey e Content-Type; mantenha Authorization conforme exigido pelo enunciado. Documentação: https://supabase.com/docs/guides/auth/passwords e https://supabase.com/docs/guides/getting-started/api-keys.

## Execução dos Testes
Execute os cinco cenários no Postman Desktop e substitua a tabela por observações reais. Não invente status, mensagens ou resultados.

| Cenário | Entrada utilizada | Esperado | Obtido | Status |
|---|---|---|---|---|
| Login válido | E-mail e senha corretos | HTTP 200 + access token | [PREENCHER] | [OK/FALHA] |
| Senha incorreta | E-mail existente + senha incorreta | Erro de autenticação | [PREENCHER] | [OK/FALHA] |
| Usuário inexistente | E-mail não cadastrado | Acesso negado/erro | [PREENCHER] | [OK/FALHA] |
| Campos vazios | E-mail e senha vazios | Erro de validação | [PREENCHER] | [OK/FALHA] |
| Credenciais inválidas | E-mail malformado + senha de teste | Mensagem de erro | [PREENCHER] | [OK/FALHA] |

### Evidências dos testes
Inclua prints reais de cada cenário mostrando requisição, status e resposta. Oculte tokens e credenciais:
- Login válido: [arquivo]
- Senha incorreta: [arquivo]
- Usuário inexistente: [arquivo]
- Campos vazios: [arquivo]
- Credenciais inválidas: [arquivo]

## Registro dos Testes
Registre os resultados em planilha/registro_testes.xlsx. A planilha contém os campos solicitados e não deve guardar senha ou token. A documentação ajuda a repetir os testes, comparar esperado com observado e rastrear falhas.

**Falhas identificadas:** [PREENCHER APÓS EXECUÇÃO]  
**Evidência da planilha preenchida:** [arquivo em prints/]

## Resultados Obtidos
- **Total executado:** [PREENCHER]
- **Aprovados:** [PREENCHER]
- **Reprovados:** [PREENCHER]
- **Resumo das respostas e erros:** [PREENCHER COM O QUE FOI OBSERVADO]

## Conclusão
[Comente se os testes foram executados corretamente, se a autenticação funcionou, dificuldades, falhas, melhorias possíveis e a importância de validar endpoint, método, headers, body e respostas HTTP em testes caixa cinza.]

## Estrutura do repositório
README.md, postman/, prints/, planilha/registro_testes.xlsx



