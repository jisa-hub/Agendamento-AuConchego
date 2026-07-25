# Documento de Segurança - AuConchego Banho e Tosa

## Visão Geral
Este documento descreve as medidas de segurança implementadas para proteger o acesso administrativo do sistema.

## Medidas de Segurança Implementadas

### 1. Autenticação no Servidor (Back-end)
- **Localização**: `src/app/api/admin-login/route.ts`
- **Descrição**: A verificação do PIN é realizada exclusivamente no servidor através de uma API route
- **Benefício**: O PIN nunca é exposto ao código front-end, não sendo visível via "inspecionar elemento"

### 2. Hash do PIN
- **Algoritmo**: SHA-256 (crypto do Node.js)
- **Descrição**: O PIN é armazenado e verificado em formato hash, nunca em texto puro
- **Benefício**: Mesmo com acesso ao banco de dados ou código, não é possível recuperar o PIN original

### 3. Variáveis de Ambiente
- **Variáveis**:
  - `ADMIN_PIN`: PIN do administrador (apenas servidor)
  - `ADMIN_LOG_KEY`: Chave para acessar logs de segurança (apenas servidor)
  - `NEXT_PUBLIC_WHATSAPP_NUMBER`: Número do WhatsApp (público)
- **Arquivo**: `.env.local` (não versionado no git)
- **Proteção**: `.gitignore` já configurado para ignorar `.env*.local`

### 4. Rate Limiting (Proteção contra Força Bruta)
- **Limite**: 5 tentativas por IP
- **Período**: Bloqueio por 15 minutos após exceder o limite
- **Descrição**: Sistema impede tentativas repetidas de login
- **Benefício**: Protege contra ataques de força bruta

### 5. Sistema de Logs
- **Registro**: Todas as tentativas de login (sucesso e falha)
- **Informações registradas**:
  - Timestamp
  - Endereço IP
  - Resultado (sucesso/falha)
- **Acesso**: Apenas via API com chave de autenticação
- **Retenção**: Últimos 100 registros

### 6. Expiração de Sessão
- **Duração**: 2 horas de inatividade
- **Descrição**: Sessão administrativa expira automaticamente
- **Benefício**: Reduz risco de acesso não autorizado em sessões abandonadas

### 7. HTTPS (Recomendação de Produção)
- **Requisito**: Todo o site deve usar HTTPS em produção
- **Benefício**: Criptografa dados transmitidos, incluindo o PIN durante o login

## Configuração Inicial

### 1. Criar arquivo .env.local
```bash
# Na raiz do projeto
ADMIN_PIN=774859
ADMIN_LOG_KEY=gerar-uma-chave-secreta-aqui
NEXT_PUBLIC_WHATSAPP_NUMBER=5587988564114
```

### 2. Gerar chave de logs segura
```bash
# Usar gerador de senhas ou comando:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Reiniciar servidor
```bash
npm run dev
```

## Boas Práticas de Segurança

### Para o Administrador
1. **Nunca compartilhar o PIN por canais inseguros** (e-mail, SMS, WhatsApp)
2. **Usar gerenciador de senhas** (Bitwarden, 1Password) para compartilhar credenciais
3. **Trocar o PIN imediatamente** se houver suspeita de vazamento
4. **Trocar o PIN** ao trocar de desenvolvedor
5. **Revisar logs regularmente** para identificar tentativas suspeitas

### Para o Desenvolvedor
1. **Nunca commitar** o arquivo `.env.local`
2. **Nunca expor** variáveis de ambiente sensíveis no código front-end
3. **Usar apenas** variáveis `NEXT_PUBLIC_*` para dados que devem ser públicos
4. **Manter** o `.gitignore` atualizado
5. **Implementar** HTTPS em produção
6. **Monitorar** logs de segurança regularmente

## Acesso aos Logs

Para acessar os logs de tentativas de login (apenas para desenvolvimento):

```bash
curl -X GET http://localhost:3000/api/admin-login \
  -H "x-admin-key: sua-chave-secreta"
```

**Atenção**: Remover o endpoint GET em produção ou usar autenticação mais robusta.

## Verificação de Segurança

### Checklist antes de colocar em produção:
- [ ] Arquivo `.env.local` criado com PIN seguro
- [ ] `.env.local` está no `.gitignore`
- [ ] HTTPS configurado
- [ ] Rate limiting testado
- [ ] Logs de acesso funcionando
- [ ] PIN não está em nenhum arquivo versionado
- [ ] Chave de logs gerada e configurada
- [ ] Endpoint GET de logs removido ou protegido em produção

## Contingência

### Se o PIN for comprometido:
1. Alterar imediatamente no `.env.local`
2. Reiniciar o servidor
3. Notificar desenvolvedor
4. Revisar logs para identificar tentativas suspeitas
5. Considerar implementar 2FA se necessário

### Se houver tentativas de invasão:
1. Revisar logs de acesso
2. Bloquear IPs suspeitos (se necessário)
3. Considerar aumentar o rate limiting
4. Implementar 2FA
5. Notificar equipe de segurança

## Suporte

Em caso de dúvidas sobre segurança, entre em contato com o desenvolvedor responsável.
