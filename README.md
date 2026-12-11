# Santander-Ciberseguranca-Zero-pratica-2026

# 🛡️ Simulação de Ataques de Força Bruta com Kali Linux, Medusa e Hydra

> **Projeto Prático de Cibersegurança** — Análise de vulnerabilidades de autenticação, execução de testes de intrusão controlados (FTP, Web Form e SMB) e estratégias de mitigação defensiva.

---

## ⚠️ Aviso Legal (Disclaimer)

Este projeto foi desenvolvido estritamente para **fins educacionais** em um ambiente virtualizado, isolado e controlado. As técnicas e ferramentas demonstradas aqui não devem ser utilizadas contra sistemas, redes ou dispositivos sem autorização prévia e explícita do proprietário.

---

## 📋 Índice

1. [Objetivo do Projeto](#-objetivo-do-projeto)
2. [Arquitetura e Configuração do Ambiente](#-arquitetura-e-configuração-do-ambiente)
3. [Preparação das Wordlists](#-preparação-das-wordlists)
4. [Execução dos Ataques Simulados](#-execução-dos-ataques-simulados)
   - [Cenário 1: Força Bruta em FTP](#cenário-1-força-bruta-em-ftp)
   - [Cenário 2: Automação em Formulário Web (DVWA)](#cenário-2-automação-em-formulário-web-dvwa)
   - [Cenário 3: Enumeração e Password Spraying em SMB](#cenário-3-enumeração-e-password-spraying-em-smb)
5. [Medidas de Prevenção e Mitigação](#-medidas-de-prevenção-e-mitigação)
6. [Conclusão](#-conclusão)

---

## 🎯 Objetivo do Projeto

Simular cenários reais de comprometimento de credenciais utilizando as ferramentas **Medusa** e **Hydra** no **Kali Linux** contra serviços intencionalmente vulneráveis hospedados no **Metasploitable 2** (incluindo a aplicação **DVWA**), validando os acessos obtidos e propondo contramedidas técnicas eficazes para cada vetor explorado.

---

## 🖥️ Arquitetura e Configuração do Ambiente

O laboratório foi estruturado no **Oracle VM VirtualBox** utilizando uma rede interna isolada (*Host-Only*) para garantir que nenhum pacote de ataque seja roteado para fora da máquina hospedeira.

### Topologia de Rede

* **Hypervisor:** VirtualBox
* **Interface de Rede:** `vboxnet0` (Modo: *Host-Only Adapter* / Placa exclusiva de hospedeiro)
* **Sub-rede:** `192.168.56.0/24`

| Máquina Virtual | Sistema Operacional | Papel no Cenário | Endereço IP |
| :--- | :--- | :--- | :--- |
| **VM 01** | Kali Linux | Atacante (*Red Team*) | `192.168.56.102` |
| **VM 02** | Metasploitable 2 | Alvo Vulnerável | `192.168.56.101` |

### Reconhecimento Inicial

Para confirmar a conectividade e identificar os serviços ativos no alvo, foi executada uma varredura de portas e versões com o `nmap`:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

> 📸 **[INSIRA AQUI O PRINT DA SAÍDA DO NMAP]**
> *Exemplo: `![Varredura Nmap](./img/01-nmap-scan.png)`*

---

## 📝 Preparação das Wordlists

Para otimizar o tempo de execução dos testes mantendo a fidelidade técnica, foram criadas duas listas personalizadas contendo combinações de usuários e senhas comuns:

```bash
mkdir -p ~/projeto-medusa && cd ~/projeto-medusa

# Criação da wordlist de usuários
cat << 'EOF' > users.txt
user
msfadmin
admin
root
EOF

# Criação da wordlist de senhas
cat << 'EOF' > passwords.txt
123456
password
qwerty
msfadmin
EOF
```

---

## ⚔️ Execução dos Ataques Simulados

### Cenário 1: Força Bruta em FTP

O serviço `vsftpd` (porta 21) foi alvo de um ataque de dicionário cruzando todas as combinações entre `users.txt` e `passwords.txt`.

* **Comando executado:**
  ```bash
  medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M ftp -t 6
  ```
  * `-h`: Host alvo.
  * `-U` / `-P`: Listas de usuários e senhas.
  * `-M ftp`: Módulo específico para o protocolo FTP.
  * `-t 6`: Execução com 6 *threads* simultâneas.

* **Resultado e Validação de Acesso:**
  O Medusa identificou credenciais válidas (ex: `msfadmin:msfadmin` e `user:user`). O acesso foi validado manualmente via cliente FTP:
  ```bash
  ftp 192.168.56.101
  ```

> 📸 **[INSIRA AQUI O PRINT DO MEDUSA ENCONTRANDO A SENHA FTP E DO LOGIN REALIZADO]**
> *Exemplo: `![Ataque FTP](./img/02-medusa-ftp.png)`*

---

### Cenário 2: Automação em Formulário Web (DVWA)

Neste cenário, automatizamos tentativas de autenticação em formulário Web **Damn Vulnerable Web Application (DVWA)**.

* **Preparação:**
  1. Acesso à URL `http://192.168.56.101/dvwa/` e tente acessar o sistema com usuário e senha aleatórios.
  2. Extração das requisições Form data através do método POST via ferramentas de desenvolvedor do navegador (`F12`).
  
> 📸 **[INSIRA AQUI O PRINT DO NAVEGADOR COM A FERRAMENTA DE DESENVOLVEDOR]**
> *Exemplo: `![Ataque DVWA](./img/03-hydra-dvwa-browser.png)`*

* **Comando executado:**
  ```bash
  hydra -L users.txt -P passwords.txt 192.168.56.101 http-post-form \
    "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
    -t 6
  ```
  * `-L` / `-P`: Listas de usuários e senhas.
  * `http-post-form`: Parâmetros passados no método POST.
  * `-t 6`: Execução com 6 *threads* simultâneas.
  
* **Resultado e Validação de Acesso:**
  Usuário `admin` e senha `password` foi descoberta e validada diretamente na interface web do DVWA, exibindo a mensagem de boas-vindas da área restrita.

> 📸 **[INSIRA AQUI O PRINT DO MEDUSA NO WEB-FORM E DA TELA DE SUCESSO NO DVWA]**
> *Exemplo: `![Ataque DVWA](./img/04-hydra-dvwa.png)`*

---

### Cenário 3: Enumeração e Password Spraying em SMB

Diferente da força bruta tradicional, o **Password Spraying** testa **uma única senha comum contra vários usuários** para evitar políticas de bloqueio de conta (*account lockout*).

* **Etapa 1 — Enumeração de Usuários (Sessão Nula):**
  Utilizamos o `enum4linux` para listar os usuários locais expostos pelo serviço Samba sem necessidade de autenticação prévia:
  ```bash
  enum4linux -U 192.168.56.101 | tee enum4-smb-output.txt
  ```
  Os usuários identificados (`user`, `msfadmin`, `service`, `postgres`) foram salvos no arquivo `smb_users.txt`.
  
  ```bash
  # Criação da wordlist de usuários
  cat << 'EOF' > smb_users.txt
  user
  msfadmin
  service
  postgres
  EOF

  # Criação da wordlist de senhas
  cat << 'EOF' > senhas_spray.txt
  password
  123456
  Welcome123
  msfadmin
  EOF
  ```

* **Etapa 2 — Execução do Password Spraying:**
  Testamos as senhas da lista de senhas contra toda a lista de usuários enumerados:
  ```bash
  medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
  ```
  * `-h`: Host alvo.
  * `-U` / `-P`: Listas de usuários e senhas.
  * `-M smbnt`: Módulo do Medusa para autenticação SMB/NetBIOS.
  * `-t 2`: Execução com 4 *threads* simultâneas.
  * `-T 50`: Até 50 hosts em paralelo.

* **Resultado e Validação de Acesso:**
  Com a credencial `service:service` comprometida, listamos os compartilhamentos disponíveis na rede via `smbclient`:
  ```bash
  smbclient -L //192.168.56.101 -U msfadmin%msfadmin
  ```

> 📸 **[INSIRA AQUI O PRINT DO ENUM4LINUX, DO MEDUSA SMB E DO SMBCLIENT]**
> *Exemplo: `![Ataque SMB](./img/05-medusa-smb.png)`*

---

## 🛡️ Medidas de Prevenção e Mitigação

A tabela abaixo consolida as falhas exploradas durante os testes e as recomendações técnicas de *hardening* para mitigar os riscos:

| Vetor / Serviço | Vulnerabilidade Explorada | Medidas de Mitigação Recomendadas |
| :--- | :--- | :--- |
| **Política de Credenciais** | Senhas fracas, previsíveis e iguais ao nome de usuário. | Exigir senhas complexas (mínimo de 12 caracteres), proibir senhas comuns via dicionário no cadastro e implementar **MFA (Autenticação Multifator)**. |
| **FTP (Porta 21)** | Tráfego em texto claro e ausência de limite de tentativas de login. | Substituir o FTP tradicional por **SFTP** (via SSH); configurar o **Fail2Ban** para bloquear IPs após $N$ falhas; restringir o acesso via firewall. |
| **Aplicação Web (HTTP)** | Ausência de *rate limiting*, CAPTCHA ou atraso progressivo em falhas de login. | Implementar **Rate Limiting** no servidor web/WAF, inserir **CAPTCHA** após 3 tentativas incorretas e aplicar bloqueio temporário de conta (*Account Lockout*). |
| **SMB (Portas 139/445)** | Enumeração anônima de usuários (*Null Session*) e reutilização de senhas. | Desabilitar sessões nulas (`restrict anonymous = 2` no `smb.conf`), bloquear portas SMB na borda da rede e monitorar eventos de falha de logon em um **SIEM**. |

---

## ✅ Conclusão

A realização deste laboratório demonstrou na prática como serviços mal configurados e políticas de senhas frágeis expõem ambientes corporativos a comprometimentos rápidos e automatizados. O uso do **Medusa**  e **Hydra** evidenciaram a facilidade com que credenciais podem ser descobertas em múltiplos protocolos quando não há controles básicos de defesa em profundidade — como bloqueio de tentativas, desativação de enumeração anônima e autenticação multifator.
