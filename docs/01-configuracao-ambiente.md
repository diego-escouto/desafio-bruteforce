# Configuração do Ambiente de Laboratório

Este documento descreve como montar o laboratório isolado usado neste projeto.

> ⚠️ **Todo o laboratório fica em rede host-only, sem acesso à internet.**
> Isso garante que os ataques simulados **nunca** saiam do ambiente controlado.

## 1. Software necessário

- [VirtualBox](https://www.virtualbox.org/) (ou VMware)
- [Kali Linux](https://www.kali.org/get-kali/) — máquina atacante
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/) — máquina alvo vulnerável

## 2. Topologia da rede

```
          ┌───────────────── Rede Host-Only (vboxnet0) ──────────────────┐
          │                                                               │
   ┌──────┴───────┐                                        ┌─────────────┴─────┐
   │  Kali Linux  │   ───────  ataques (Medusa)  ───────▶  │  Metasploitable 2 │
   │  (atacante)  │                                        │     (alvo)        │
   │192.168.56.101│                                        │  192.168.56.102   │
   └──────────────┘                                        └───────────────────┘
```

Os IPs acima são **exemplos**. Confirme os seus com `ip a` (Kali) e `ifconfig` (Metasploitable).

## 3. Configurando a rede host-only no VirtualBox

1. **Arquivo > Ferramentas > Gerenciador de Rede** → crie uma rede *Host-Only* (ex.: `vboxnet0`).
2. Em cada VM: **Configurações > Rede > Adaptador 1** → conectado a **"Placa somente de hospedeiro (Host-Only)"**.
3. (Opcional) Deixe o Adaptador 2 desabilitado para garantir isolamento total.

## 4. Credenciais padrão do Metasploitable 2

- Login do sistema: `msfadmin` / `msfadmin`

## 5. Verificando conectividade

No Kali:

```bash
# Descobrir o IP do alvo na mesma rede
nmap -sn 192.168.56.0/24

# Confirmar portas/serviços abertos no alvo
nmap -sV 192.168.56.102
```

Serviços esperados no Metasploitable 2 (entre outros):

| Porta | Serviço | Cenário |
|-------|---------|---------|
| 21    | vsftpd (FTP) | Cenário 1 |
| 80    | Apache / DVWA | Cenário 2 |
| 139/445 | Samba (SMB) | Cenário 3 |

## 6. Acessando o DVWA

1. No navegador do Kali, acesse `http://192.168.56.102/dvwa/`
2. Login inicial: `admin` / `password`
3. Em **DVWA Security**, defina o nível como **low** para o exercício de força bruta.
