## Desafio de Projeto - Santander - Cibersegurança 2026
# Simulando Ataques de Brute Force
Descrição do Desafio:
Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

## Configuração da rede do alvo
<img width="744" height="387" alt="1" src="imagens\metasploitable.png" />

## Configuração Kali Linux
<img width="1365" height="767" alt="1" src="imagens\kali.png" />

## Teste de Conectividade por Ping
<img width="528" height="227" alt="2" src="imagens\ping.png" />

## Escaneando Portas e Serviços
<img width="776" height="349" alt="2" src="imagens\ftp-1.png" />

## Criando a lista de senhas e usúarios 
A lista também será utilizada para realizar o ataque de força bruta na aplicação Web do DVWA.

<img width="491" height="102" alt="4" src="imagens\ftp-2.png" />

## Ataque de brute-force no serviço FTP utilizando Medusa 
É encontrada uma combinação de usuário e senha, e posteriormente é possível fazer a autenticação no serviço.

<img width="1267" height="542" alt="5" src="imagens\ftp-3.png" />

## Ataque de Brute-Force em formúlarios Web utilizando Medusa
Identificando chaves do formulário da requisição.

<img width="1219" height="797" alt="5" src="imagens\dvwa-1.png" />

## Simulação ataque em formúlarios Web
Encontrado a combinação de usuário e senha para acesso.

<img width="1219" height="504" alt="5" src="imagens\dvwa-2.png" />

## Realizado acesso e validação da credencial

<img width="1219" height="797" alt="5" src="imagens\dvwa-3.png" />

## Ataque em SMB e Password Spraying
Executada a enumeração de usuários no alvo.

<img width="1219" height="797" alt="5" src="imagens\smb-1.png" />

<img width="1219" height="797" alt="5" src="imagens\smb-2.png" />

## Criando a lista de senhas e usúarios 
A lista também será utilizada para realizar o ataque de força bruta na aplicação Web do DVWA.

<img width="620" height="101" alt="5" src="imagens\smb-3.png" />

## Realizado o Password spraying

<img width="1214" height="288" alt="5" src="imagens\smb-4.png" />

## Validação de acesso no SMB

<img width="750" height="395" alt="5" src="imagens\smb-5.png" />