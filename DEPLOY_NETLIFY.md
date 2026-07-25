# Guia de Deploy no Netlify - AuConchego Banho e Tosa

## Pré-requisitos
- Conta no Netlify (https://www.netlify.com)
- Repositório Git (GitHub, GitLab ou Bitbucket)
- Projeto configurado e testado localmente

## Passo a Passo para Deploy

### 1. Preparar o Repositório
```bash
# Commitar todas as alterações
git add .
git commit -m "Preparando para deploy no Netlify"

# Push para o repositório remoto
git push origin main
```

### 2. Configurar no Netlify

1. **Acessar o Netlify**
   - Entre em https://app.netlify.com
   - Faça login na sua conta

2. **Criar novo site**
   - Clique em "Add new site" → "Import an existing project"
   - Conecte com seu provedor Git (GitHub, GitLab ou Bitbucket)
   - Selecione o repositório `banho-tosa-agendamento`

3. **Configurar Build Settings**
   - **Build command**: `npm run build`
   - **Publish directory**: `.next`
   - **Node version**: `18` (ou superior)

   *Nota: O arquivo `netlify.toml` já configura isso automaticamente*

### 3. Configurar Variáveis de Ambiente

No Netlify, vá em:
`Site settings` → `Build & deploy` → `Environment variables`

Adicione as seguintes variáveis:

```
ADMIN_PIN=774859
ADMIN_LOG_KEY=gerar-uma-chave-secreta-aqui
NEXT_PUBLIC_WHATSAPP_NUMBER=5587988564114
```

**IMPORTANTE:**
- `ADMIN_PIN`: Use um PIN seguro e diferente do padrão
- `ADMIN_LOG_KEY`: Gere uma chave secreta usando:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

### 4. Deploy Automático

Após configurar, o Netlify fará o deploy automaticamente:
- Cada push no repositório
- Cada pull request merged

### 5. Verificar o Deploy

1. Acesse a URL fornecida pelo Netlify
2. Teste o fluxo completo:
   - Página inicial
   - Agendamento
   - Login administrativo
   - Painel admin

## Configurações Adicionais

### HTTPS
O Netlify fornece HTTPS automaticamente com certificados SSL gratuitos (Let's Encrypt).

### Domínio Personalizado
1. Vá em `Domain settings`
2. Clique em `Add custom domain`
3. Digite seu domínio
4. Configure os DNS conforme instruções do Netlify

### Redirecionamentos
O arquivo `netlify.toml` já configura redirecionamentos para o Next.js.

## Solução de Problemas

### Build falha
- Verifique se todas as dependências estão no `package.json`
- Verifique a versão do Node.js (deve ser 18+)
- Veja os logs de build no Netlify

### Variáveis de ambiente não funcionam
- Verifique se os nomes estão corretos
- `ADMIN_PIN` não deve ter prefixo `NEXT_PUBLIC_`
- `NEXT_PUBLIC_WHATSAPP_NUMBER` deve ter o prefixo

### API routes não funcionam
- Verifique se o arquivo `netlify.toml` está configurado corretamente
- O plugin `@netlify/plugin-nextjs` deve estar instalado

### Rate limiting não funciona após deploy
- O rate limiting atual usa memória (Map)
- Em produção, considere usar Redis ou banco de dados
- Para sites com pouco tráfego, a implementação atual é suficiente

## Manutenção

### Atualizar o site
```bash
# Fazer alterações localmente
git add .
git commit -m "Descrição da alteração"
git push origin main

# O Netlify fará deploy automático
```

### Monitorar logs
- Acesse `Deploys` no painel do Netlify
- Veja os logs de build e funções

### Backup
- O Netlify mantém histórico de deploys
- Você pode reverter para qualquer versão anterior

## Segurança em Produção

### Antes do deploy final:
- [ ] Alterar `ADMIN_PIN` para um valor seguro
- [ ] Gerar e configurar `ADMIN_LOG_KEY`
- [ ] Remover ou proteger endpoint GET de logs
- [ ] Testar rate limiting
- [ ] Verificar se HTTPS está ativo
- [ ] Revisar logs de acesso

### Após o deploy:
- [ ] Monitorar tentativas de login
- [ ] Revisar logs regularmente
- [ ] Manter o PIN seguro
- [ ] Atualizar dependências regularmente

## Suporte

Para problemas específicos do Netlify:
- Documentação: https://docs.netlify.com
- Suporte: https://www.netlify.com/support

Para problemas do projeto:
- Consulte `SEGURANCA.md` para questões de segurança
- Consulte `README.md` para informações do projeto
