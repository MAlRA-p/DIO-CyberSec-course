1 — Ambiente utilizado

Kali Linux (atacante): 192.168.56.100 — medusa v2.x, hydra v9.x

Metasploitable 2 (FTP, SMB): 192.168.56.101

DVWA (Web): 192.168.56.102


2 — Resultados (simulados)
FTP — 2025-10-19

Host / Serviço: 192.168.56.101 — vsftpd (Metasploitable2)

Objetivo: Força bruta contra usuário test para identificar credencial fraca.

Comando utilizado:

medusa -h 192.168.56.101 -u test -P wordlists/ftp_passwords.txt -M ftp -t 6


Wordlist: wordlists/ftp_passwords.txt (120 entradas — ex.: 1234, password, admin123)

Duração: 2025-10-19 09:12 → 2025-10-19 09:16 (≈ 4 minutos)

O que aconteceu (observado):

Medusa executou tentativas rapidamente; nas primeiras 30 tentativas o servidor respondeu normalmente.

A partir da ~50ª tentativa houve aumento de latência (possível throttling ou sobrecarga).

Na tentativa 87 o Medusa reportou sucesso: test:123456.

Validação do acesso:

ftp 192.168.56.101 → login test:123456 aceito; ls mostrou arquivos no diretório.

Evidências: images/2025-10-19_ftp_medusa_output.png, images/2025-10-19_ftp_client_list.png

Impacto / Severidade: Alta — acesso a arquivos do servidor; risco de exfiltração/modificação.

Mitigação recomendada: bloquear conta após X tentativas (account lockout), exigir senhas fortes, usar SFTP/FTPS, monitoramento de tentativas anômalas.

Web (DVWA — formulário) — 2025-10-20

Host / Serviço: 192.168.56.102 — DVWA (nível de segurança: médio)

Objetivo: Força bruta no formulário de login para demonstrar comportamento da aplicação sob tentativas automatizadas.

Comando utilizado (exemplo com hydra):

hydra -l admin -P wordlists/web_passwords.txt 192.168.56.102 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=incorrect" -t 8


Wordlist: wordlists/web_passwords.txt (80 entradas)

Duração: 2025-10-20 14:05 → 2025-10-20 14:25 (≈ 20 minutos, com throttling)

O que aconteceu (observado):

Requisições iniciais retornavam a mensagem de erro do login.

Após ~30 tentativas a aplicação respondeu mais lentamente e em alguns momentos aplicou bloqueio temporário por IP.

Tentativa 58 resultou em sucesso: admin:letmein — detectado via redirecionamento para /dvwa/vulnerabilities/.

Validação do acesso:

Acesso ao painel DVWA confirmado via navegador; conteúdo do painel visível. Screenshot salva.

Evidências: images/2025-10-20_dvwa_hydra_output.png, images/2025-10-20_dvwa_dashboard.png

Impacto / Severidade: Moderada a Alta — acesso administrativo à aplicação; possível escalonamento.

Mitigação recomendada: rate limiting por IP/conta, CAPTCHA, bloqueio temporário/aplicação de lockout, hashing seguro (bcrypt/argon2), WAF.

SMB — 2025-10-21

Host / Serviço: 192.168.56.101 — SMB (Metasploitable2)

Objetivo: Password spraying + enumeração de usuários para verificar exposição.

Comandos utilizados:

Enumeração:

enum4linux -a 192.168.56.101 > notes/enum4linux_192_168_56_101.txt


Password spraying (medusa):

medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/smb_passwords.txt -M smb -t 8


Wordlists: wordlists/smb_users.txt (10 usuários), wordlists/smb_passwords.txt (40 senhas comuns)

Duração: 2025-10-21 11:00 → 2025-10-21 11:30 (≈ 30 minutos)

O que aconteceu (observado):

enum4linux retornou lista de usuários e algumas shares públicas.

Medusa recebeu NT_STATUS_LOGON_FAILURE para a maioria das tentativas; nenhuma credencial válida encontrada.

Observou-se pequenas diferenças de timing nas respostas que permitiram inferir possíveis contas existentes (risco de enumeração por timing).

Validação do acesso: tentativas com smbclient confirmaram que as credenciais testadas eram inválidas.

Evidências: images/2025-10-21_enum4linux_output.png, images/2025-10-21_medusa_smb_output.png

Impacto / Severidade: Moderada — mesmo sem sucesso direto, enumeração e informações expostas aumentam superfície de ataque.

Mitigação recomendada: políticas de lockout, restringir contas que podem se autenticar remotamente, remover shares desnecessárias, monitoramento e MFA.
