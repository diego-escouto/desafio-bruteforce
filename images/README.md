# Pasta de Capturas de Tela

Coloque aqui os screenshots que comprovam a execução do laboratório.
Sugestão de imagens para capturar:

| Arquivo sugerido | O que mostrar |
|------------------|---------------|
| `01-rede-hostonly.png` | Configuração da rede host-only no VirtualBox |
| `02-nmap-alvo.png` | Saída do `nmap -sV` identificando os serviços |
| `03-ftp-account-found.png` | Medusa encontrando a credencial FTP (`ACCOUNT FOUND`) |
| `04-ftp-login.png` | Login real no FTP com a credencial descoberta |
| `05-dvwa-config.png` | DVWA com security level em "low" |
| `06-dvwa-bruteforce.png` | Resultado do ataque ao formulário web |
| `07-smb-enum.png` | Enumeração de usuários via `enum4linux` |
| `08-smb-spraying.png` | Resultado do password spraying SMB |

Depois de adicionar as imagens, referencie-as no `README.md` principal, por exemplo:

```markdown
![Medusa encontrou credencial FTP](images/03-ftp-account-found.png)
```

> Dica: no Kali, use a ferramenta de captura de tela (tecla `PrtScn` ou o app
> **Screenshot**) e salve os arquivos diretamente nesta pasta.
