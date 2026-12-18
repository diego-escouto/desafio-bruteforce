# Comandos Úteis (Referência Rápida)

## Medusa — básico

```bash
# Ver módulos disponíveis
medusa -d

# Ajuda de um módulo específico (ex.: http)
medusa -M http -q

# Estrutura geral
medusa -h <ALVO> -U <usuarios.txt> -P <senhas.txt> -M <modulo> -t <threads> -f -v 4
```

### Principais parâmetros

| Flag | Significado |
|------|-------------|
| `-h` / `-H` | host único / arquivo com vários hosts |
| `-u` / `-U` | usuário único / arquivo de usuários |
| `-p` / `-P` | senha única / arquivo de senhas |
| `-M` | módulo (ftp, http, smbnt, ssh, etc.) |
| `-m` | parâmetros do módulo (ex.: FORM, DIR) |
| `-t` | threads (conexões paralelas) |
| `-f` | para no primeiro acesso válido por host |
| `-F` | para no primeiro acesso válido (global) |
| `-v` | verbosidade (0 a 6) |
| `-O` | arquivo de log da saída |

## Enumeração e reconhecimento

```bash
# Varredura de hosts na rede host-only
nmap -sn 192.168.56.0/24

# Serviços e versões do alvo
nmap -sV 192.168.56.102

# Enumeração SMB
enum4linux -a 192.168.56.102
nmap --script smb-enum-users -p445 192.168.56.102
```

## Geração de wordlists (opcional)

```bash
# Crunch: gera combinações (cuidado com o tamanho!)
crunch 4 4 0123456789 -o numeros4.txt

# Usar as wordlists famosas do Kali
ls /usr/share/wordlists/
zcat /usr/share/wordlists/rockyou.txt.gz | head -n 100 > senhas-rockyou-top100.txt
```

## Salvando evidências

```bash
# Redirecionar a saída para arquivo E mostrar na tela
medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M ftp -t 4 -f | tee resultado-ftp.txt
```
