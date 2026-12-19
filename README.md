# Ataques de Força Bruta com Medusa e Kali Linux

## Projeto Prático – Santander Zero to Hero Cybersecurity / DIO

## Objetivo

Este projeto foi desenvolvido como parte do desafio prático da formação em Cybersecurity da DIO em parceria com o Santander. O objetivo foi compreender, na prática, como ataques de força bruta podem comprometer serviços vulneráveis utilizando o Kali Linux e a ferramenta Medusa em um ambiente de laboratório controlado.

Todos os testes foram realizados exclusivamente em máquinas virtuais configuradas para fins educacionais. Nenhuma técnica foi utilizada contra sistemas reais ou sem autorização.


# Ambiente utilizado

O laboratório foi montado utilizando o VirtualBox com duas máquinas virtuais conectadas por uma rede Host-Only:

- Kali Linux (máquina atacante)
- Metasploitable 2 (máquina vulnerável)

Ferramentas utilizadas:

- Kali Linux
- VirtualBox
- Medusa
- Nmap
- FTP
- SMBClient
- DVWA (Damn Vulnerable Web Application)


# Descoberta dos hosts

O primeiro passo foi identificar quais máquinas estavam disponíveis na rede.

Para isso foi utilizado o comando:

```bash
sudo nmap -sn 192.168.56.0/24
```

O resultado identificou os hosts ativos na rede Host-Only, permitindo localizar a máquina Metasploitable 2 que seria utilizada como alvo dos testes.


# Enumeração dos serviços

Após identificar o alvo, foi realizada uma varredura para descobrir quais serviços estavam disponíveis.

Comando utilizado:

```bash
nmap -sV -p 21,22,80,139,445,3306 192.168.56.101
```

A análise revelou diversos serviços em execução, incluindo FTP, SSH, HTTP, SMB e MySQL, permitindo selecionar os protocolos utilizados durante os ataques simulados.


# Cenário 1 – Ataque de força bruta em FTP

O primeiro teste consistiu em realizar um ataque de força bruta contra o serviço FTP utilizando a ferramenta Medusa.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 4
```

Foram utilizadas listas simples de usuários e senhas para simular tentativas automáticas de autenticação.

Ao final da execução, a ferramenta encontrou uma credencial válida.

Posteriormente, o acesso foi validado utilizando o próprio cliente FTP, confirmando que o usuário e a senha encontrados realmente permitiam autenticação no serviço.


# Cenário 2 – Ataque ao formulário Web (DVWA)

Na sequência foi utilizado o DVWA (Damn Vulnerable Web Application), configurado em nível de segurança baixo, para simular um ataque de força bruta contra um formulário de autenticação.

Após realizar o login inicial na aplicação, foi executado o Medusa utilizando o módulo HTTP para automatizar as tentativas de login.

Durante a execução, a ferramenta identificou credenciais válidas para acesso ao sistema, demonstrando como aplicações vulneráveis podem ser comprometidas quando utilizam senhas previsíveis.


# Cenário 3 – Password Spraying em SMB

O último cenário teve como objetivo demonstrar um ataque de Password Spraying contra o serviço SMB.

Inicialmente foi criada uma lista de usuários e outra contendo senhas comuns.

Em seguida foi utilizado o módulo SMB do Medusa para realizar tentativas de autenticação utilizando as credenciais definidas.

Após a identificação de um acesso válido, foi realizada a validação utilizando o comando `smbclient`, comprovando que o compartilhamento estava acessível.

Essa etapa demonstrou como senhas fracas ou reutilizadas podem comprometer serviços de compartilhamento de arquivos.


# Recomendações de mitigação

Durante a realização do laboratório foi possível observar que ataques de força bruta tornam-se eficientes quando existem credenciais fracas e ausência de mecanismos de proteção.

Como medidas de mitigação destacam-se:

- utilização de senhas fortes e exclusivas;
- autenticação multifator (MFA);
- bloqueio temporário de contas após diversas tentativas inválidas;
- limitação da taxa de tentativas de autenticação (Rate Limiting);
- monitoramento constante dos logs de acesso;
- substituição do FTP por protocolos seguros como SFTP ou FTPS;
- desativação do SMBv1 e utilização de versões mais recentes do protocolo;
- aplicação de regras de firewall para restringir acessos;
- atualização periódica dos serviços e sistemas operacionais.

---

# Conclusão

A realização deste laboratório permitiu compreender, de forma prática, o funcionamento de ataques de força bruta contra diferentes serviços de rede utilizando o Kali Linux e a ferramenta Medusa.

Além da execução dos ataques, foi possível validar os acessos obtidos e analisar medidas de segurança capazes de reduzir significativamente esse tipo de vulnerabilidade.

O projeto contribuiu para consolidar conhecimentos sobre auditoria de segurança, identificação de vulnerabilidades e boas práticas de proteção de serviços em ambientes controlados.
