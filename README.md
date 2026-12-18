# bootcamp-cyber-desafio1
Criando um Ataque Brute Force de senhas com Medusa e Kali Linux
# 🛡️ Simulação de Reconhecimento e Força Bruta (Nmap + Medusa)

![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Área](https://img.shields.io/badge/Área-Cibersegurança-blue)

## 📌 Sobre o Projeto
Este projeto documenta um laboratório prático de cibersegurança realizado em ambiente controlado, simulando as etapas de **reconhecimento de rede**, **varredura de serviços** e **ataque de força bruta** contra os serviços **FTP** e **SMB**, com o objetivo de compreender como essas falhas ocorrem e como mitigá-las.

> **Contexto:** Desafio prático desenvolvido durante o bootcamp de Cibersegurança.

## 🎯 Objetivos
- [x] Validar a conectividade entre as máquinas do laboratório (`ip a` e `ping`)
- [x] Mapear portas abertas e serviços ativos com o **Nmap**
- [x] Realizar ataque de força bruta no serviço **FTP** utilizando o **Medusa**
- [x] Validar o acesso obtido no FTP com as credenciais descobertas
- [x] Realizar ataque de força bruta no serviço **SMB** com o **Medusa**

## 🛠️ Ferramentas Utilizadas
* **Sistema Operacional:** Kali Linux
* **Reconhecimento e Varredura:** Nmap
* **Ataque de Força Bruta:** Medusa

## 🚀 Passo a Passo e Evidências

### 1. Conectividade no Laboratório
Verificação dos endereços IP e teste de comunicação entre a máquina atacante e o alvo utilizando `ip a` e `ping`.

![Conectividade](Images/1_conectividade.png)

### 2. Varredura de Rede com Nmap
Identificação de portas abertas e serviços em execução no host alvo (como FTP e SMB).

![Varredura com Nmap](Images/2_nmap.png)

### 3. Força Bruta no FTP com Medusa
Execução do Medusa para testar combinações de usuários e senhas contra o serviço FTP.

![Força Bruta FTP](Images/3_medusa_ftp.png)

### 4. Validação de Login no FTP
Confirmação do acesso bem-sucedido ao servidor FTP utilizando as credenciais encontradas na etapa anterior.

![Validação de Login FTP](Images/4_login_ftp.png)

### 5. Ataque SMB com Medusa
Execução de força bruta direcionada ao serviço SMB no ambiente de testes.

![Ataque SMB](Images/5_medusa_smb.png)

## 🛡️ Como Proteger (Mitigações)
* **Política de senhas fortes:** Utilizar senhas longas, complexas e únicas para cada serviço.
* **Bloqueio de tentativas (Rate Limiting / Fail2ban):** Limitar o número de tentativas de login malsucedidas e bloquear IPs suspeitos temporariamente.
* **Desativar serviços legados/inseguros:** Substituir o FTP por alternativas seguras como **SFTP** ou **FTPS** e restringir o acesso ao SMB apenas à rede interna.
* **Autenticação Multifator (MFA):** Sempre que possível, adicionar uma camada extra de verificação.

## ⚠️ Aviso Legal (Disclaimer)
Este projeto foi desenvolvido exclusivamente para fins educacionais e em ambiente de laboratório isolado e autorizado. A execução dessas técnicas em sistemas sem permissão prévia é ilegal.

---
