# Medidas de Mitigação contra Ataques de Força Bruta

Este documento reúne as contramedidas recomendadas para cada cenário testado,
além de boas práticas gerais. É a parte **defensiva** do projeto — tão importante
quanto entender o ataque.

## Boas práticas gerais

| Medida | Por que funciona |
|--------|------------------|
| **Políticas de senha forte** (12+ caracteres, complexidade) | Aumenta o espaço de busca, tornando a força bruta inviável no tempo |
| **Bloqueio de conta / rate limiting** | Limita o nº de tentativas, derrotando a repetição automatizada |
| **MFA (autenticação multifator)** | Mesmo com a senha correta, o atacante não entra |
| **Desabilitar contas e serviços não usados** | Reduz a superfície de ataque (ex.: FTP anônimo) |
| **Monitoramento e alertas (SIEM/IDS)** | Detecta rajadas de logins falhos em tempo real |
| **Fail2ban** | Bane automaticamente IPs com muitas falhas de autenticação |

## Cenário 1 — FTP

- Substituir FTP em texto claro por **SFTP/FTPS** (credenciais criptografadas).
- Desabilitar login **anônimo** (`anonymous_enable=NO` no vsftpd).
- Aplicar `fail2ban` com um *jail* para vsftpd.
- Restringir o acesso ao serviço por firewall (apenas IPs confiáveis).

Exemplo de jail do Fail2ban para vsftpd (`/etc/fail2ban/jail.local`):

```ini
[vsftpd]
enabled  = true
port     = ftp,ftp-data,ftps,ftps-data
logpath  = /var/log/vsftpd.log
maxretry = 5
bantime  = 3600
```

## Cenário 2 — Formulário Web (DVWA)

- **Rate limiting** por IP/sessão e atraso progressivo após falhas.
- **CAPTCHA** após N tentativas malsucedidas.
- **Bloqueio temporário** da conta após várias falhas.
- **Tokens anti-CSRF** e cookies `HttpOnly` + `Secure`.
- Mensagens de erro **genéricas** ("usuário ou senha inválidos") para não revelar se o usuário existe.
- Comparar com os níveis **medium/high/impossible** do próprio DVWA para ver o efeito das defesas.

## Cenário 3 — SMB / Password Spraying

- **Política de bloqueio de conta** (account lockout) bem calibrada.
- **MFA** no acesso a recursos de rede.
- Desabilitar **SMBv1** e protocolos legados.
- **Monitorar** tentativas de autenticação distribuídas (spraying gera muitos logins falhos em contas diferentes a partir de um mesmo IP).
- Segmentação de rede e princípio do **menor privilégio**.

## Resumo

> Ataques de força bruta exploram **senhas fracas** e **ausência de limites**.
> A defesa em profundidade combina: senhas fortes + MFA + bloqueio/rate limiting
> + monitoramento. Nenhuma camada isolada é suficiente.
