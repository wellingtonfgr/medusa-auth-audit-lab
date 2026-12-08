# Testes de Força Bruta e Password Spraying com Medusa

Documentação dos testes práticos realizados em ambiente de laboratório controlado usando Kali Linux, Metasploitable 2 e a ferramenta Medusa, com foco nos serviços FTP, formulário web (DVWA) e SMB.

## Ambiente de Laboratório

- **VirtualBox** com duas VMs configuradas em rede **Host-Only** (`192.168.56.0/24`):
  - **Atacante:** Kali Linux (`192.168.56.x` / NAT + Host-Only)
  - **Alvo:** Metasploitable 2 (`192.168.56.101`)

### Descoberta e reconhecimento inicial

Identificação do host alvo na rede interna e verificação dos serviços expostos:

```bash
nmap -sn 192.168.56.0/24
nmap -sV -p 21,80,139,445 192.168.56.101
```

Portas utilizadas nos testes:
- `21/tcp` (FTP)
- `80/tcp` (HTTP / DVWA)
- `139/tcp` e `445/tcp` (SMB)

## Wordlists

Para os testes foram criadas listas simples manualmente no diretório `wordlists/`:

- [`wordlists/users.txt`](wordlists/users.txt): lista curta de usuários comuns e padrões do ambiente.
- [`wordlists/passwords.txt`](wordlists/passwords.txt): lista curta de senhas fracas/padrão.
- [`wordlists/smb_users.txt`](wordlists/smb_users.txt): lista montada a partir da enumeração de usuários no SMB.

## Cenário 1: Força Bruta em FTP

Teste de combinações de usuário e senha contra o serviço FTP na porta `21`.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp
```

Parâmetros utilizados:
- `-h`: IP do alvo.
- `-U` / `-P`: arquivos com a lista de usuários e senhas.
- `-M ftp`: módulo FTP do Medusa.

### Validação

Com as credenciais encontradas na saída do Medusa (por exemplo, `msfadmin:msfadmin`), a autenticação foi validada diretamente pelo cliente FTP:

```bash
ftp 192.168.56.101
```

## Cenário 2: Automação de Tentativas em Formulário Web (DVWA)

O Metasploitable 2 disponibiliza a aplicação DVWA em `http://192.168.56.101/dvwa/login.php`.

Antes de montar o comando no Medusa, a página de login foi inspecionada pela aba **Network** do navegador para identificar os campos enviados na requisição `POST`:
- `username`
- `password`
- `Login=Login`

Também foi verificada a mensagem retornada na resposta quando o login falha (`Login failed`), usada como sinal de negação (`DENY-SIGNAL`).

```bash
medusa -h 192.168.56.101 \
  -U wordlists/users.txt \
  -P wordlists/passwords.txt \
  -M web-form \
  -m FORM:"dvwa/login.php" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Login failed"
```

### Validação

Quando o Medusa não encontra a string `Login failed` na resposta, o par testado é marcado como válido (no DVWA padrão, `admin:password`), sendo confirmado pelo acesso direto no navegador em `http://192.168.56.101/dvwa/login.php`.

## Cenário 3: Enumeração SMB e Password Spraying

Em vez de testar dezenas de senhas por usuário, o cenário simula um ataque em cadeia: primeiro a coleta de usuários válidos e depois o teste de uma única senha comum contra toda a lista (password spraying), reduzindo o volume de tentativas por conta.

### 1. Enumeração de usuários via Nmap

```bash
nmap --script smb-enum-users -p 139,445 192.168.56.101
```

Os usuários retornados pelo script (como `msfadmin`, `user`, `service`, `postgres`, entre outros) foram salvos em `wordlists/smb_users.txt`.

### 2. Password spraying com Medusa

Teste de uma senha comum contra toda a lista enumerada usando o módulo `smbnt`:

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -p msfadmin -M smbnt
```

*(O mesmo procedimento pode ser repetido por rodadas com outras senhas comuns, como `123456` ou `password`, usando `-p`.)*

### 3. Validação com `smbclient`

Listagem dos compartilhamentos disponíveis e teste de acesso com a credencial válida:

```bash
smbclient -L //192.168.56.101 -U msfadmin
smbclient //192.168.56.101/tmp -U msfadmin
```

## Medidas de Mitigação

- **Política de senhas e remoção de padrões:** exigir senhas longas e únicas, além de remover ou alterar credenciais padrão de instalação (`msfadmin`, `admin/password`, contas de serviço sem senha forte).
- **Bloqueio e limitação de tentativas:** configurar bloqueio temporário após falhas consecutivas (ex.: `fail2ban` para serviços como FTP/SSH e políticas de lockout em contas de sistema) e aplicar *rate limiting* nas rotas de autenticação web.
- **Proteções adicionais em formulários web:** uso de tokens anti-CSRF por requisição, CAPTCHA após falhas seguidas e autenticação multifator (MFA) sempre que aplicável.
- **Redução de superfície de ataque:** desabilitar serviços legados ou inseguros em texto claro (substituir FTP por SFTP/SCP) e restringir o acesso ao SMB apenas às sub-redes necessárias via firewall, evitando enumeração anônima de usuários.
