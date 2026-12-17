# Auditoria de senhas com Kali Linux e Medusa

Projeto desenvolvido para o desafio da DIO sobre ataques de força bruta e medidas de prevenção. O laboratório envolveu reconhecimento de serviços, testes de autenticação em FTP e DVWA e um exercício de password spraying em SMB.

> Os testes descritos se restringem ao ambiente de laboratório. Este documento foi reconstruído a partir das minhas anotações: o histórico completo do terminal não foi preservado. Comandos e resultados ainda sem evidências estão identificados ao longo do texto.

## Objetivos

- Entender a diferença entre força bruta e password spraying.
- Utilizar wordlists para testar credenciais no laboratório.
- Relacionar enumeração de usuários e testes de autenticação.
- Verificar acessos com clientes dos serviços.
- Identificar medidas para reduzir o risco de ataques contra senhas.

## Ambiente e ferramentas

| Componente | Utilização |
| --- | --- |
| Kali Linux | Sistema utilizado para executar as ferramentas |
| Metasploitable 2 | Máquina vulnerável do laboratório |
| `192.168.56.102` | Endereço do alvo registrado nas anotações |
| DVWA | Aplicação web utilizada no exercício de autenticação |
| Nmap | Identificação de portas e versões de serviços |
| Medusa | Automação de tentativas de autenticação |
| enum4linux | Enumeração de informações de SMB e usuários |
| smbclient | Teste de autenticação e listagem de compartilhamentos |

A proposta do desafio utiliza VirtualBox e rede host-only. A configuração exata dos adaptadores e as versões das ferramentas não foram registradas nas anotações disponíveis.

**Observação sobre a rede:** host-only e rede interna são modos distintos do VirtualBox. O endereço privado do alvo, por si só, não comprova qual modo foi utilizado.

## 1. Reconhecimento do alvo

Inicialmente, verifiquei a conectividade com a máquina vulnerável e utilizei o Nmap para examinar portas associadas aos serviços do exercício.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

| Parâmetro | Função |
| --- | --- |
| `-sV` | Tentar identificar o serviço e sua versão nas portas encontradas abertas |
| `-p 21,22,80,445,139` | Restringir a análise às portas indicadas |
| `192.168.56.102` | Definir o alvo do laboratório |

As portas selecionadas são normalmente associadas a FTP (21), SSH (22), HTTP (80), SMB (445) e sessão NetBIOS (139). A seleção dessas portas no comando não significa que todas estavam abertas: essa conclusão depende da saída do Nmap.

O `ping` verifica respostas de conectividade por ICMP; a descoberta de portas foi feita com Nmap. O comando exato e a saída do teste de conectividade não foram preservados.

## 2. Teste de autenticação em FTP

### Conexão manual

Utilizei o cliente FTP para iniciar uma conexão com o alvo:

```bash
ftp 192.168.56.102
```

Abrir uma conexão com o serviço não comprova autenticação bem-sucedida. Para confirmar acesso, é necessário observar a resposta do servidor após informar as credenciais.

### Wordlists

Criei dois arquivos de texto para organizar as tentativas:

| Arquivo | Conteúdo |
| --- | --- |
| `users.txt` | Nomes de usuários candidatos, um por linha |
| `pass.txt` | Senhas candidatas, uma por linha |

O conteúdo original das listas não foi preservado neste registro. Por isso, não foram incluídas listas reconstruídas como se fossem as utilizadas no teste.

### Execução com Medusa

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

| Parâmetro | Função |
| --- | --- |
| `-h` | Endereço do alvo |
| `-U` | Arquivo com os usuários candidatos |
| `-P` | Arquivo com as senhas candidatas |
| `-M ftp` | Módulo de autenticação FTP |
| `-t 6` | Até seis logins testados simultaneamente |

O teste utiliza combinações das listas para verificar credenciais no serviço FTP. Embora o desafio use o termo força bruta, o uso de uma lista de senhas candidatas caracteriza um ataque de dicionário, em vez de uma busca exaustiva por todas as sequências possíveis.

**Registro do resultado:** o comando foi recuperado das anotações, mas sua saída e as credenciais eventualmente aceitas ainda não estão documentadas aqui.

## 3. Tentativas de autenticação no DVWA

No cenário web, o objetivo foi automatizar tentativas contra o formulário de login do DVWA usando as listas de usuários e senhas.

As anotações fazem referência ao caminho `dvwa/login.php`, aos campos `username`, `password` e `Login` e ao texto `Login failed` como possível indicador de falha.

### Comando registrado

Comando reconstruído das anotações, com `-t 6` corrigido e aspas normalizadas e fechadas para leitura no shell:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
  -m PAGE:'dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'Fail=Login failed' -t 6
```

**Observação técnica:** este bloco preserva os parâmetros informados na prática e não foi reexecutado. A correção de `-t` e das aspas não valida o uso de `FORM` e `Fail` com o módulo `http`. Para reproduzir o teste, é necessário conferir o módulo de formulário e sua sintaxe na versão instalada do Medusa, além da requisição real do DVWA, incluindo eventuais cookies e tokens de sessão ou de proteção contra CSRF.

**Registro do resultado:** não há saída preservada que permita afirmar sucesso na autenticação web. Esta etapa documenta o procedimento relatado e sua intenção.

## 4. Enumeração de usuários e password spraying em SMB

### Enumeração

Utilizei o enum4linux para coletar informações do alvo e registrar a saída em um arquivo:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

A opção `-a` solicita o conjunto de enumerações da ferramenta. O operador `|` encaminha a saída padrão ao `tee`, que a exibe no terminal e grava em `enum4_output.txt`.

Em seguida, consultei o arquivo com:

```bash
less enum4_output.txt
```

O `less` permite percorrer o texto e localizar informações relevantes. A partir da saída, identifiquei possíveis contas para compor uma lista de usuários. A presença de um nome na enumeração não comprova que a conta permite autenticação.

### Preparação e teste de senhas

Depois da enumeração, organizei as listas e utilizei o Medusa no serviço SMB:

| Arquivo | Conteúdo |
| --- | --- |
| `smb_users.txt` | Usuários candidatos identificados na enumeração, um por linha |
| `spray_senhas.txt` | Senhas candidatas para o teste, uma por linha |

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P spray_senhas.txt -M smbnt -t 6
```

O comando foi reconstruído com os nomes dos arquivos informados e o módulo `smbnt`, destinado à autenticação SMB. A saída da execução não foi preservada.

No **password spraying**, uma mesma senha é testada contra várias contas antes de passar à próxima senha. Na abordagem de força bruta por conta, várias senhas são testadas contra o mesmo usuário.

**Observação sobre a estratégia:** o comando registra um teste de credenciais em SMB, mas o uso de duas listas não garante uma ordem de password spraying. Para caracterizar spraying, é necessário verificar se uma senha foi testada contra as várias contas antes de passar à seguinte. A ordem efetiva das tentativas não foi preservada nos registros.

### Verificação com smbclient

Utilizei a conta `msfadmin`, identificada durante a prática, para testar a listagem de compartilhamentos:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A opção `-L` solicita a listagem de serviços/compartilhamentos disponíveis no servidor. A opção `-U` informa o usuário, e a senha é solicitada pelo cliente.

A execução desse comando registra uma tentativa de validação. Para comprovar autenticação, é preciso analisar a resposta do servidor e verificar se houve uso da conta informada ou eventual acesso como convidado. Listar compartilhamentos também não comprova permissão de leitura ou escrita nos arquivos.

**Registro do resultado:** a saída do smbclient ainda não foi adicionada ao projeto.

## 5. Situação das evidências

| Etapa | Informação disponível | Informação pendente |
| --- | --- | --- |
| Reconhecimento | Comando Nmap | Portas abertas e versões retornadas |
| FTP | Comandos do cliente e Medusa | Saídas e resultado da autenticação |
| DVWA | Comando anotado com `-t 6` corrigido | Validação do módulo, parâmetros e resultado |
| Enumeração SMB | Comandos enum4linux e less | Saída da enumeração |
| Medusa em SMB | Comando reconstruído e nomes das wordlists | Ordem das tentativas e resultado |
| Validação SMB | Comando smbclient | Resposta do servidor e permissões obtidas |

As capturas poderão ser organizadas em uma pasta `images/` e inseridas nas seções correspondentes. Até que sejam adicionadas, este documento não apresenta resultados de autenticação como comprovados.

## 6. Medidas de prevenção

| Medida | Contribuição para a segurança |
| --- | --- |
| Senhas longas, exclusivas e sem padrões previsíveis | Reduzir a eficácia de listas de senhas comuns |
| Remoção ou alteração de credenciais padrão | Evitar acesso com contas conhecidas de instalação |
| MFA, quando suportado | Adicionar uma etapa além da senha |
| Limitação e atraso progressivo de tentativas | Reduzir a velocidade dos testes automatizados |
| Monitoramento de falhas por conta e entre várias contas | Identificar força bruta e password spraying |
| Restrições de rede e firewall | Limitar quem pode alcançar os serviços |
| Desativação de serviços e contas desnecessários | Reduzir a superfície de ataque |
| Princípio do menor privilégio em SMB | Limitar o impacto de uma conta comprometida |
| Substituição de FTP sem criptografia por SFTP ou FTPS | Proteger credenciais em trânsito; não impede, isoladamente, tentativas de senha |

Bloqueios de conta exigem planejamento: limites muito rígidos podem ser explorados para impedir usuários legítimos de acessar o sistema. A proteção deve combinar controles de autenticação, monitoramento e restrição de exposição.

## 7. Aprendizados

Com esta prática, compreendi como o reconhecimento de serviços orienta os testes de autenticação e como a enumeração de usuários pode fornecer candidatos para uma auditoria de senhas.

Também percebi a importância de diferenciar a execução de uma ferramenta da comprovação de um resultado. Registrar comandos, saídas e condições do ambiente é essencial para tornar o trabalho verificável. Em uma próxima execução, pretendo preservar os logs e capturas de cada etapa, além das versões das ferramentas e das wordlists utilizadas.

## Referências

- [Desafio DIO — material de apoio](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux — Medusa e parâmetros gerais](https://www.kali.org/tools/medusa/)
- [Medusa — documentação do projeto](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — manual oficial](https://nmap.org/book/)
- [DVWA — repositório oficial](https://github.com/digininja/DVWA)

---

Projeto educacional desenvolvido para documentar a prática e os aprendizados do desafio da DIO.
