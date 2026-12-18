# Ataques de Força Bruta com Medusa em Ambiente Controlado (Docker + WSL2)

Projeto desenvolvido como parte do desafio de projeto da **Digital Innovation One (DIO)**,
com o objetivo de simular e documentar ataques de força bruta em diferentes serviços
(FTP, formulário web e SMB), utilizando ferramentas de auditoria de segurança em um
ambiente totalmente controlado e isolado.

> ⚠️ **Aviso ético:** todos os testes aqui documentados foram realizados exclusivamente
> em ambientes propositalmente vulneráveis, criados e controlados pelo autor, sem
> qualquer conexão com sistemas de terceiros. Técnicas de força bruta e password
> spraying só devem ser aplicadas em ambientes com autorização explícita.

---

## 🎯 Objetivo

Compreender, na prática, como funcionam ataques de força bruta contra diferentes
serviços de rede e aplicações web, utilizando o **Medusa** como ferramenta principal,
e identificar/documentar medidas de mitigação eficazes contra esse tipo de ataque.

---

## 🧱 Adaptação do ambiente proposto

O desafio original sugere o uso de **Kali Linux** e **Metasploitable2** em máquinas
virtuais no VirtualBox, com rede host-only. Por limitação de recursos de hardware,
o ambiente foi adaptado para uma abordagem mais leve, usando **containers Docker
dentro do WSL2 (Windows Subsystem for Linux)**, mantendo o mesmo objetivo pedagógico:

| Proposta original | Adaptação utilizada |
|---|---|
| VM Kali Linux (atacante) | WSL2 (Ubuntu) com Medusa e Hydra instalados |
| VM Metasploitable2 (alvo) | Containers Docker isolados, cada um simulando um serviço vulnerável |
| Rede host-only (VirtualBox) | Rede Docker (`bridge`) isolada, com acesso via `localhost` |

### Ambiente final

- **Atacante:** WSL2 (Ubuntu), com `medusa`, `hydra` e `smbclient` instalados
- **Alvo 1 — FTP:** container `fauria/vsftpd`
- **Alvo 2 — Web:** container `vulnerables/web-dvwa` (DVWA)
- **Alvo 3 — SMB:** container `dperson/samba`
- **Orquestração:** Docker Compose, isolando os três alvos numa rede `bridge` própria (`brutenet`)

O arquivo [`docker-compose.yml`](./docker-compose.yml) sobe os três ambientes de uma vez:

```bash
sudo docker compose up -d
```

---

## 🛠️ Ferramentas utilizadas

- **Docker / Docker Compose** — orquestração dos ambientes vulneráveis
- **Medusa** — ferramenta principal de força bruta
- **Hydra** — utilizada como alternativa no cenário de SMB
- **smbclient** — enumeração de compartilhamentos SMB
- **curl** — inspeção de respostas HTTP e verificação de proteções (CSRF)

### Wordlists utilizadas

Arquivos disponíveis na pasta [`/wordlists`](./wordlists):

- [`usuarios.txt`](./wordlists/usuarios.txt): `admin`, `testuser`, `root`, `user`
- [`senhas.txt`](./wordlists/senhas.txt): `123456`, `password`, `admin123`, `senha123`, `letmein`, `qwerty`

> Wordlists propositalmente pequenas e simples, com foco didático — o objetivo é
> demonstrar o funcionamento do ataque, não realizar um teste de força bruta
> exaustivo com dicionários massivos.

---

## 🧪 Cenário 1: Força bruta em FTP

### Comando utilizado

```bash
medusa -h 127.0.0.1 -n 2121 -U usuarios.txt -P senhas.txt -M ftp
```

### Resultado

O Medusa testou sistematicamente todas as combinações de usuário e senha contra o
serviço FTP e **encontrou a credencial válida com sucesso**:

```
2026-12-18 20:17:38 ACCOUNT FOUND: [ftp] Host: 127.0.0.1 User: testuser Password: 123456 [SUCCESS]
```

### Conclusão

O serviço FTP, por padrão, não possui nenhum mecanismo de limitação de tentativas
(rate limiting) ou bloqueio de conta, o que o torna um alvo fácil para ataques de
força bruta — mesmo com uma wordlist pequena, a credencial foi descoberta em
segundos.

### Recomendações de mitigação

- Desabilitar FTP em favor de protocolos criptografados (SFTP/FTPS)
- Implementar bloqueio de conta após N tentativas falhas (ex: `fail2ban`)
- Restringir acesso FTP por IP de origem (firewall/allowlist)
- Utilizar autenticação por chave, quando possível, em vez de senha

---

## 🧪 Cenário 2: Força bruta em formulário web (DVWA)

### Primeira tentativa

```bash
medusa -h 127.0.0.1 -n 8080 -U usuarios.txt -P senhas.txt -M http \
  -m FORM:"/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

Essa tentativa gerou um **falso positivo**: o Medusa reportou sucesso para
*todos* os usuários testados, inclusive combinações incorretas. O motivo apareceu
no próprio log de saída:

```
WARNING: Invalid method: FORM.
```

O módulo `http` do Medusa não reconhece `FORM` como parâmetro válido — o módulo
correto para esse tipo de ataque é o `web-form`. Esse foi um aprendizado importante
sobre a necessidade de validar os resultados de uma ferramenta de segurança, em
vez de confiar cegamente na saída "SUCCESS".

### Investigação da aplicação alvo

Antes de corrigir o comando, foi feita uma inspeção do formulário de login do DVWA:

```bash
curl -s http://localhost:8080/login.php | grep -i token
```

Resultado:

```html
<input type='hidden' name='user_token' value='2311ca176d0e1b015edfa705f38f66b8' />
```

Essa descoberta revelou que o **DVWA utiliza um token CSRF (`user_token`) gerado
dinamicamente a cada carregamento da página de login** — mesmo com o nível de
segurança da aplicação configurado em "Low".

### Conclusão

Um ataque de força bruta simples e direto, sem lógica para capturar e reenviar o
token CSRF a cada tentativa, **não é capaz de autenticar com sucesso** no
formulário do DVWA. Isso demonstra, na prática, uma mitigação eficaz contra
ferramentas de automação que não foram construídas especificamente para contornar
esse tipo de proteção (o que exigiria um script personalizado, capturando o token
antes de cada requisição — fora do escopo padrão do Medusa).

### Recomendações de mitigação

- Utilizar tokens CSRF de uso único em formulários sensíveis (já demonstrado como eficaz)
- Implementar bloqueio de conta e/ou atraso progressivo (*exponential backoff*) após tentativas falhas
- Adicionar CAPTCHA após algumas tentativas malsucedidas
- Monitorar e alertar sobre múltiplos logins falhos em curto intervalo de tempo

---

## 🧪 Cenário 3: Password spraying em SMB

### Enumeração de usuários e compartilhamentos

```bash
smbclient -L //127.0.0.1 -p 1445 -U testuser%123456
```

Resultado:

```
Sharename       Type      Comment
---------       ----      -------
compartilhado   Disk
IPC$            IPC       IPC Service (Samba Server)
SMB1 disabled -- no workgroup available
```

A enumeração funcionou e revelou os compartilhamentos disponíveis. O próprio
cliente já indicou um detalhe importante: o protocolo **SMB1 está desabilitado**
no servidor.

### Tentativa de ataque com Medusa

```bash
medusa -h 127.0.0.1 -n 1445 -U usuarios.txt -P senhas.txt -M smbnt
```

Resultado:

```
ERROR: smbnt.mod: Unknown security mode request: 00. Proceeding using ENCRYPTED password mode.
ACCOUNT FOUND: [smbnt] Host: 127.0.0.1 User: testuser Password: 123456 [ERROR (0xFFFFFF:UNKNOWN_ERROR_CODE)]
```

Apesar da linha dizer "ACCOUNT FOUND", o status real é um **erro de protocolo**
(`UNKNOWN_ERROR_CODE`), não uma autenticação válida. O módulo `smbnt` do Medusa foi
construído para o protocolo SMB1/NTLM clássico, incompatível com o servidor Samba
moderno utilizado no laboratório (que opera em SMB2/3).

### Tentativa de ataque com Hydra (ferramenta alternativa)

```bash
hydra -L usuarios.txt -P senhas.txt 127.0.0.1 -s 1445 smb
```

Resultado:

```
[ERROR] target smb://127.0.0.1:1445/ does not support SMBv1
```

O Hydra confirmou exatamente a mesma limitação, de forma mais explícita.

### Conclusão

Duas ferramentas clássicas de força bruta (Medusa e Hydra) falharam pelo mesmo
motivo: **o servidor Samba utilizado não opera mais com SMB1**, apenas com
SMB2/SMB3. Isso demonstra, na prática, que desabilitar versões antigas e
inseguras do protocolo SMB é, por si só, uma mitigação eficaz contra ferramentas
legadas de força bruta e enumeração.

### Recomendações de mitigação

- Desabilitar SMB1 em todos os servidores (boa prática já adotada por padrão em
  versões modernas do Samba e do Windows Server)
- Utilizar autenticação multifator sempre que possível
- Monitorar tentativas de autenticação SMB via logs e soluções de SIEM
- Aplicar políticas de bloqueio de conta após tentativas falhas
- Para testes de segurança em ambientes SMB2/3, utilizar ferramentas atualizadas
  com suporte nativo ao protocolo (ex: NetExec/CrackMapExec)

---

## 📌 Conclusões gerais do projeto

| Cenário | Resultado | Causa |
|---|---|---|
| FTP | ✅ Credencial comprometida | Ausência de rate limiting e bloqueio de conta |
| Web (DVWA) | 🛡️ Ataque mitigado | Token CSRF dinâmico a cada requisição |
| SMB | 🛡️ Ataque mitigado | Protocolo SMB1 desabilitado; incompatibilidade com módulos legados |

Esse projeto reforçou, na prática, um princípio central de segurança da
informação: **serviços sem controles de autenticação adequados (como o FTP
testado aqui) são extremamente vulneráveis a ataques simples e automatizados**,
enquanto aplicações e protocolos modernos, com proteções como tokens CSRF e
versões atualizadas de protocolos de rede, conseguem neutralizar ferramentas de
ataque tradicionais sem qualquer configuração adicional de segurança.

Também ficou evidente a importância de **validar os resultados de ferramentas de
segurança** — o falso positivo observado no Cenário 2 (uso do método `FORM`
inválido no módulo `http`) é um lembrete de que a saída de uma ferramenta deve
sempre ser interpretada com senso crítico, nunca aceita automaticamente.

---

## 🧰 Como reproduzir este ambiente

1. Instalar o Docker (ou Docker Compose) no WSL2 ou Linux de sua preferência
2. Clonar este repositório
3. Subir o ambiente:
   ```bash
   sudo docker compose up -d
   ```
4. Instalar as ferramentas de ataque:
   ```bash
   sudo apt install medusa hydra smbclient -y
   ```
5. Configurar o DVWA: acessar `http://localhost:8080/setup.php`, clicar em
   "Create / Reset Database", fazer login (`admin` / `password`) e definir o
   nível de segurança em "DVWA Security" como "Low"
6. Executar os comandos de cada cenário descritos acima

---

## 📚 Referências

- [Medusa – Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Hydra – THC-Hydra GitHub](https://github.com/vanhauser-thc/thc-hydra)
- [Docker Compose – Documentação oficial](https://docs.docker.com/compose/)

---

## 👤 Autor

Projeto desenvolvido como parte do desafio de projeto da trilha de Segurança da
Informação da [Digital Innovation One (DIO)](https://www.dio.me/).
