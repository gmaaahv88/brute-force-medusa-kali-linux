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

Simulei um ataque de **força bruta** para descobrir a senha de um usuário via **SSH**, usando
a ferramenta **Medusa** no **Kali Linux**. No fim, pesquisei também **como me proteger** desse
tipo de ataque — que, pra mim, foi a parte mais importante do aprendizado.

---

## 🧠 Entendendo o conceito (do meu jeito)

Força bruta é basicamente **tentativa e erro em alta velocidade**: a ferramenta vai testando
várias senhas até acertar. Em vez de testar "na sorte", usei um **ataque de dicionário**, que
é quando você usa uma lista pronta de senhas comuns (chamada de *wordlist*) e deixa a
ferramenta experimentar uma por uma.

Foi aí que caiu a ficha pra mim: se a senha do alvo for uma dessas senhas óbvias
(tipo `123456` ou `admin`), ela é descoberta em **segundos**.

---

## 🛠️ Ferramentas que usei

| Ferramenta | Pra que serviu |
|------------|----------------|
| **Kali Linux** | O sistema "do atacante", onde rodei os comandos. |
| **Metasploitable 2** | A máquina alvo (feita de propósito pra ser vulnerável). |
| **VirtualBox** | Onde as duas máquinas virtuais rodam. |
| **Nmap** | Pra descobrir o alvo na rede e ver quais portas estão abertas. |
| **Medusa** | A estrela do projeto: a ferramenta que faz o brute force. |

---

## 🖥️ Como montei o laboratório

Deixei as duas máquinas virtuais na **mesma rede** dentro do VirtualBox, pra que uma
conseguisse enxergar a outra:

| Papel | Sistema | IP (no meu caso) | Login |
|-------|---------|------------------|-------|
| Atacante | Kali Linux | `192.168.56.100` | `kali` / `kali` |
| Alvo | Metasploitable 2 | `192.168.56.101` | `msfadmin` / `msfadmin` |

> Os IPs do seu lab provavelmente vão ser diferentes — vale conferir com o comando `ifconfig`.

![Minhas duas VMs rodando no VirtualBox](prints/00-ambiente.png)

---

## 🚶‍♀️ Passo a passo (do jeito que eu fiz)

### 1️⃣ Achar o alvo na rede

Primeiro precisei descobrir o IP da máquina alvo:

```bash
nmap -sn 192.168.56.0/24
```

![Descobrindo os hosts da rede](prints/01-nmap-hosts.png)

---

### 2️⃣ Ver quais portas estão abertas

Depois olhei quais serviços o alvo tinha rodando. Confirmei que a **porta 22 (SSH)** estava
aberta — era por ali que eu ia atacar:

```bash
nmap -sV 192.168.56.101
```

![Portas e serviços do alvo](prints/02-nmap-servicos.png)

---

### 3️⃣ Preparar a lista de senhas (wordlist)

Aqui eu tropecei um pouco 😅. O Kali já vem com uma wordlist gigante chamada `rockyou.txt`,
mas ela vem compactada. Pra usar, precisei descompactar:

```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

Como a `rockyou.txt` tem **mais de 14 milhões de senhas** e demora muito, pra esta
demonstração eu criei uma lista pequena só com senhas comuns (está no arquivo
[`senhas.txt`](senhas.txt) deste repositório):

```bash
printf 'admin\n123456\nroot\nmsfadmin\npassword\n' > senhas.txt
```

![Minha wordlist de teste](prints/03-wordlist.png)

---

### 4️⃣ Rodar o ataque com o Medusa

Esse foi o comando principal do projeto:

```bash
medusa -h 192.168.56.101 -u msfadmin -P senhas.txt -M ssh
```

Pra não decorar, anotei o que cada parte significa:

| Parte | O que faz |
|-------|-----------|
| `-h` | O IP do alvo. |
| `-u` | O usuário que quero testar. |
| `-P` | O arquivo com as senhas (a wordlist). |
| `-M` | O tipo de serviço atacado (aqui, `ssh`). |

Quando o Medusa acerta a senha, ele mostra uma linha de **sucesso**, que foi o momento mais
legal do projeto:

```
ACCOUNT FOUND: [ssh] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Medusa encontrando a senha](prints/04-medusa-sucesso.png)

---

### 5️⃣ Confirmar que a senha funciona mesmo

Pra fechar, entrei no alvo usando a senha que o Medusa descobriu:

```bash
ssh msfadmin@192.168.56.101
```

![Acesso confirmado via SSH](prints/05-acesso-ssh.png)

---

## 💡 O que eu aprendi (e como se proteger)

A maior lição foi perceber **como é fácil** quebrar uma senha fraca. Por isso, pesquisei o que
poderia ter sido feito para impedir esse ataque:

| Medida de proteção | Por que ajuda |
|--------------------|---------------|
| **Usar senhas fortes** | Senhas longas, com letras, números e símbolos, não estão nas wordlists comuns. |
| **Ativar verificação em duas etapas (MFA)** | Mesmo com a senha certa, falta um segundo fator pra entrar. |
| **Usar o `fail2ban`** | Ele bloqueia o IP depois de várias tentativas erradas — trava o brute force. |
| **Login por chave SSH** | Desligar o login por senha tira o alvo do ataque. |
| **Não deixar o root logar remoto** | Diminui as portas de entrada pro atacante. |

No fim, entendi que a mesma ferramenta que um atacante usa, um profissional de segurança usa
pra **testar e proteger** o próprio ambiente. 🚀

---

## 📎 Arquivos deste repositório

- [`README.md`](README.md) — esta documentação.
- [`senhas.txt`](senhas.txt) — a wordlist pequena que usei na demonstração.
- `prints/` — pasta com as capturas de tela de cada etapa.

---

## 📚 Referências que me ajudaram

- Kali Linux – Medusa: <https://www.kali.org/tools/medusa/>
- Metasploitable 2: <https://docs.rapid7.com/metasploit/metasploitable-2/>
- Nmap: <https://nmap.org/book/man.html>

---

*Projeto feito com muito aprendizado no Bootcamp Santander – Cibersegurança do Zero à Prática (DIO).
Se você também está começando, espero que ajude! 💜*
