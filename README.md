# 🔐 Meu primeiro projeto: Ataque de Força Bruta com Medusa e Kali Linux

Olá! 👋 Este é o meu **primeiro projeto prático** do Bootcamp
**Santander – Cibersegurança do Zero à Prática** (DIO).

Estou começando agora na área de segurança da informação, então documentei este laboratório
do jeito que eu mesma gostaria de ter encontrado quando comecei: explicando cada passo com
calma, inclusive os errinhos que apareceram no caminho. A ideia aqui foi **aprender fazendo** e
entender, na prática, por que senhas fracas são um problema tão sério.

> ⚠️ **Importante:** fiz tudo em um **laboratório fechado**, atacando uma máquina virtual que é
> minha e foi feita de propósito para treino (a Metasploitable 2). Testar força bruta em
> sistemas de outras pessoas, sem permissão, é crime. Então: só pratique no seu próprio lab! 🙂

---

## 📌 O que eu fiz neste projeto

Simulei um ataque de **força bruta** para descobrir credenciais de login no serviço **FTP** de
uma máquina alvo, usando a ferramenta **Medusa** no **Kali Linux**. No fim, pesquisei também
**como me proteger** desse tipo de ataque — que, pra mim, foi a parte mais importante do
aprendizado.

---

## 🧠 Entendendo o conceito (do meu jeito)

Força bruta é basicamente **tentativa e erro em alta velocidade**: a ferramenta vai testando
várias combinações de usuário e senha até acertar. Em vez de testar "na sorte", usei um
**ataque de dicionário**, que é quando você usa listas prontas de nomes e senhas comuns
(chamadas de *wordlists*) e deixa a ferramenta experimentar uma por uma.

Foi aí que caiu a ficha pra mim: se a senha do alvo for uma dessas senhas óbvias
(tipo `msfadmin` ou `user`), ela é descoberta em **segundos**.

---

## 🛠️ Ferramentas que usei

| Ferramenta | Pra que serviu |
|------------|----------------|
| **Kali Linux** | O sistema "do atacante", onde rodei os comandos. |
| **Metasploitable 2** | A máquina alvo (feita de propósito pra ser vulnerável). |
| **VirtualBox** | Onde as duas máquinas virtuais rodam. |
| **Nmap** | Pra ver quais portas e serviços estão abertos no alvo. |
| **Medusa** | A estrela do projeto: a ferramenta que faz o brute force. |

---

## 🖥️ Como montei o laboratório

Deixei as duas máquinas virtuais na **mesma rede** dentro do VirtualBox, pra que uma
conseguisse enxergar a outra:

| Papel | Sistema | IP (no meu caso) | Login |
|-------|---------|------------------|-------|
| Atacante | Kali Linux | `192.168.56.x` | `kali` / `kali` |
| Alvo | Metasploitable 2 | `192.168.56.101` | `msfadmin` / `msfadmin` |

---

## 🚶‍♀️ Passo a passo (do jeito que eu fiz)

### 1️⃣ Confirmar que o alvo está acessível

Antes de tudo, dei um `ping` pra ter certeza de que o Kali conseguia falar com o alvo:

```bash
ping -c 3 192.168.56.101
```

Os 3 pacotes voltaram com **0% de perda** — rede funcionando, podia seguir. ✅

![Ping confirmando que o alvo responde](prints/1-ping.webp)

---

### 2️⃣ Ver quais portas e serviços estão abertos

Usei o Nmap pra escanear as principais portas e descobrir o que o alvo tinha rodando:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

O resultado mostrou vários serviços, e o que me interessou foi a **porta 21 (FTP)**, rodando
`vsftpd 2.3.4`. Era por ali que eu ia tentar entrar:

```
21/tcp  open  ftp       vsftpd 2.3.4
22/tcp  open  ssh       OpenSSH 4.7p1
80/tcp  open  http      Apache httpd 2.2.8
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X
```

![Nmap mostrando as portas e serviços abertos](prints/2-nmap.webp)

---

### 3️⃣ Testar o login manualmente (pra entender o alvo)

Antes de automatizar, tentei entrar no FTP "na mão", com uma senha qualquer, só pra ver como
o serviço respondia. Como eu não sabia a senha, ele recusou:

```bash
ftp 192.168.56.101
```

```
530 Login incorrect.
ftp: Login failed
```

Esse `530 Login incorrect` me mostrou exatamente o que eu precisava **quebrar** com o brute force.

![Tentativa de login manual no FTP falhando](prints/3-ftp-login-falho.webp)

---

### 4️⃣ Criar as listas de usuários e senhas (wordlists)

Montei dois arquivos: um com possíveis **usuários** e outro com possíveis **senhas**. Usei o
comando `echo -e`, em que o `\n` quebra a linha, criando uma palavra por linha:

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e 'user\nmsfadmin\nadmin\nroot' > pass.txt
```

Esses dois arquivos ([`users.txt`](users.txt) e [`pass.txt`](pass.txt)) estão aqui no repositório.

![Criando as wordlists users.txt e pass.txt](prints/4-wordlists.webp)

---

### 5️⃣ Rodar o ataque com o Medusa

Esse foi o comando principal do projeto. Dessa vez testei **várias combinações** de usuário e
senha de uma vez:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Pra não decorar, anotei o que cada parte significa:

| Parte | O que faz |
|-------|-----------|
| `-h` | O IP do alvo. |
| `-U` | O arquivo com a lista de **usuários**. |
| `-P` | O arquivo com a lista de **senhas**. |
| `-M` | O tipo de serviço atacado (aqui, `ftp`). |
| `-t 6` | Quantas tentativas rodar **ao mesmo tempo** (deixa mais rápido). |

O Medusa testou as combinações e encontrou credenciais válidas, mostrando a linha de
**sucesso** — o momento mais legal do projeto:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: user     Password: user     [SUCCESS]
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Medusa encontrando as credenciais válidas](prints/5-medusa-sucesso.webp)

---

### 6️⃣ Confirmar que a credencial funciona mesmo

Pra fechar, entrei no FTP do alvo usando um dos logins que o Medusa descobriu
(`msfadmin` / `msfadmin`):

```bash
ftp 192.168.56.101
```

```
230 Login successful.
```

Deu certo! O `230 Login successful` prova que o ataque funcionou e que eu consegui acesso ao
serviço. 🎯

![Acesso ao FTP confirmado com a credencial descoberta](prints/6-acesso-ftp.webp)

---

## 💡 O que eu aprendi (e como se proteger)

A maior lição foi perceber **como é fácil** quebrar credenciais fracas. Por isso, pesquisei o
que poderia ter sido feito para impedir esse ataque:

| Medida de proteção | Por que ajuda |
|--------------------|---------------|
| **Usar senhas fortes** | Senhas longas, com letras, números e símbolos, não estão nas wordlists comuns. |
| **Ativar verificação em duas etapas (MFA)** | Mesmo com a senha certa, falta um segundo fator pra entrar. |
| **Usar o `fail2ban`** | Ele bloqueia o IP depois de várias tentativas erradas — trava o brute force. |
| **Limitar tentativas de login** | Serviços que travam após X erros tornam o ataque inviável. |
| **Desativar serviços que não uso** | Um FTP antigo e exposto (como o `vsftpd 2.3.4`) é uma porta de entrada fácil. |
| **Não deixar o root logar remoto** | Diminui as portas de entrada pro atacante. |

No fim, entendi que a mesma ferramenta que um atacante usa, um profissional de segurança usa
pra **testar e proteger** o próprio ambiente. 🚀

---

## 📎 Arquivos deste repositório

- [`README.md`](README.md) — esta documentação.
- [`users.txt`](users.txt) — lista de usuários usada no ataque.
- [`pass.txt`](pass.txt) — lista de senhas usada no ataque.
- `prints/` — pasta com as capturas de tela de cada etapa.

---

## 📚 Referências que me ajudaram

- Kali Linux – Medusa: <https://www.kali.org/tools/medusa/>
- Metasploitable 2: <https://docs.rapid7.com/metasploit/metasploitable-2/>
- Nmap: <https://nmap.org/book/man.html>

---

*Projeto feito com muito aprendizado no Bootcamp Santander – Cibersegurança do Zero à Prática (DIO).
Se você também está começando, espero que ajude! 💜*
