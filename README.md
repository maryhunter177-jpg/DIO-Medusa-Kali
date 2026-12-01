# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Documentação técnica do desafio da DIO, voltada à compreensão de ataques de autenticação e à aplicação de controles defensivos.

## Aviso Legal (Disclaimer)

Todos os testes documentados neste roteiro destinam-se exclusivamente a um ambiente controlado de laboratório, para fins educacionais e de auditoria defensiva (Ethical Hacking). Execute-os somente em máquinas próprias ou com autorização expressa, dentro do escopo acordado. Não utilize estes procedimentos contra serviços públicos ou sistemas de terceiros sem autorização.

Este repositório contém documentação e wordlists didáticas. Os comandos e as saídas são exemplos para reprodução: nenhum teste foi executado durante a elaboração deste material, e não se afirma que os resultados apresentados foram observados. Ao registrar uma execução real, declare que todos os testes realizados ocorreram exclusivamente no laboratório autorizado e substitua exemplos por evidências verificadas.

## Arquitetura do Ambiente de Laboratório

| Componente | Configuração de referência |
| --- | --- |
| Máquina atacante | Kali Linux — `192.168.56.101` |
| Máquina alvo | Metasploitable 2 com DVWA — `192.168.56.102` |
| Virtualização | VirtualBox |
| Rede | Rede Interna ou Host-Only, sem adaptadores NAT ou Bridge e sem encaminhamento para redes externas |
| Serviços em escopo | FTP (21/TCP), HTTP/DVWA (80/TCP) e SMB (139/445 TCP) |

Os endereços são exemplos: confirme os IPs atribuídos às duas VMs. Ambas devem estar na mesma rede virtual isolada. Rede Interna limita a comunicação às VMs participantes; Host-Only também permite comunicação com o host. Para isolamento total do tráfego de laboratório em relação à rede externa, mantenha desativados roteamento, compartilhamento de conexão e adaptadores adicionais. Prefira Rede Interna quando o host também precisar ficar fora do segmento.

Antes da atividade, prepare snapshots e confirme a disponibilidade de Nmap, Medusa, cliente FTP, enum4linux e smbclient no Kali. O Metasploitable 2 é deliberadamente vulnerável e deve permanecer isolado. Execute os comandos a partir da raiz deste repositório no Kali; não há scripts ou aplicações a instalar neste projeto.

### Reconhecimento Inicial

Identifique os serviços ativos e suas versões nas portas autorizadas:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

A opção `-sV` tenta identificar serviço e versão; `-p` restringe as portas examinadas. Confirme quais portas estão abertas antes de continuar. Porta aberta e banner de versão não comprovam, por si só, uma vulnerabilidade ou uma credencial válida.

## Estrutura do Repositório

```text
.
├── README.md
└── wordlists/
    ├── usuarios.txt
    └── senhas.txt
```

`usuarios.txt` contém sete nomes de usuário e `senhas.txt` contém nove senhas fracas, uma entrada por linha. As listas são pequenas e exclusivamente didáticas; não representam uma política de senhas aceitável nem devem conter credenciais reais. Uma combinação completa das listas corresponde a até 63 pares por serviço, antes de considerar interrupções ou novas tentativas.

## Cenário 1: Força Bruta no Serviço FTP (Porta 21)

O módulo `ftp` do Medusa testa pares de usuário e senha por meio da autenticação do serviço FTP. A finalidade é demonstrar como credenciais previsíveis permitem acesso quando faltam controles de autenticação e limitação de tentativas.

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

Neste comando, `-h` define o alvo, `-U` lê a lista de usuários, `-P` lê a lista de senhas, `-M ftp` seleciona o módulo e `-t 4` configura quatro logins concorrentes. Concorrência não corresponde a uma taxa fixa de requisições por segundo.

### Saída esperada no terminal

Exemplo ilustrativo, condicionado à existência da conta e à aceitação da senha pelo serviço:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]
```

### Validação de acesso

Abra uma sessão interativa:

```bash
ftp 192.168.56.102
```

Informe `msfadmin` como usuário e senha somente se esse par tiver sido identificado na execução. Confirme a resposta de autenticação e encerre com `quit`. O acesso depende das permissões e configurações locais; um resultado do Medusa deve ser validado. FTP sem TLS transmite credenciais sem proteção criptográfica.

## Cenário 2: Automação de Força Bruta em Formulário Web (DVWA - Porta 80)

No navegador do Kali, acesse `http://192.168.56.102/dvwa/login.php`. Nas ferramentas de desenvolvedor, abra a aba de rede e observe uma tentativa de login controlada. Capture o método HTTP, o caminho, os parâmetros enviados, os cookies e a resposta de falha.

Os parâmetros HTTP POST de referência são:

| Campo | Função |
| --- | --- |
| `username` | Nome de usuário a testar |
| `password` | Senha a testar |
| `Login` | Campo do botão de envio, com valor `Login` |
| `PHPSESSID` | Cookie identificador da sessão PHP, quando exigido pelo fluxo |
| `security=low` | Cookie de nível de segurança do DVWA, quando utilizado pela instalação |

Cookies pertencem ao cabeçalho HTTP `Cookie`, e não aos campos POST. O valor de `PHPSESSID` deve vir da sessão efetivamente capturada; não publique sessões reais. O formulário de login e a página de exercício de brute force do DVWA são fluxos distintos: não presuma que tenham os mesmos campos, método ou proteções. O nível `low` é uma configuração didática do laboratório.

### Comando de referência com o módulo `web-form`

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form -m FORM:"/dvwa/login.php" -m DENY-SIGNAL:"Login failed" -m FORM-DATA:"post?username=&password=&Login=Login"
```

`FORM` define o caminho; `FORM-DATA` define POST e os campos, com usuário seguido de senha; `DENY-SIGNAL` define a mensagem usada para reconhecer uma falha. O comando acima não envia cookies explicitamente. Quando necessários, eles precisam ser fornecidos conforme a captura e a capacidade da versão instalada, por meio de `CUSTOM-HEADER`; a sintaxe do cabeçalho pode ser consultada na [implementação oficial do módulo web-form](https://github.com/jmk-foofus/medusa/blob/master/src/modsrc/web-form.c).

### Falsos positivos e limitações

O módulo pode sinalizar sucesso quando não encontra a mensagem de negação. Uma resposta vazia, um redirecionamento ou uma página inesperada pode produzir esse efeito. Confirme que a falha realmente contém `Login failed`, respeitando texto e capitalização, e compare uma tentativa inválida com uma autenticação válida conhecida. A ausência da mensagem não comprova acesso; valide a sessão e uma página autenticada no navegador.

Tokens CSRF dinâmicos, CAPTCHA, cookies expirados, alterações no formulário e rate limiting podem impedir o funcionamento deste comando estático. Ele não faz, por si só, a renovação de tokens ou a resolução de CAPTCHA. Não desative controles de sistemas reais para adequá-los ao exemplo. As wordlists também não garantem conter uma credencial válida do DVWA: um resultado sem sucesso pode ser correto.

## Cenário 3: Enumeração SMB e Password Spraying (Portas 139/445)

Na força bruta tradicional, várias senhas são testadas para uma conta ou para combinações de contas. No *Password Spraying*, uma única senha comum é testada contra vários usuários em uma rodada. Isso reduz a concentração de falhas por conta e pode evitar atingir rapidamente o limiar de bloqueio (*lockout*), mas não garante ausência de bloqueio ou detecção. Rodadas repetidas continuam acumulando falhas conforme a política do serviço.

### Enumeração prévia de usuários e compartilhamentos

```bash
enum4linux -a 192.168.56.102
```

Analise os usuários, grupos e compartilhamentos que o alvo permite enumerar. A quantidade de informações depende das permissões de acesso anônimo e da configuração SMB. A enumeração ajuda a verificar quais nomes da wordlist correspondem ao ambiente; ela não comprova que suas senhas são válidas.

### Password Spraying com Medusa

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -p msfadmin -M smbnt -t 2
```

`-p msfadmin` define uma única senha, enquanto `-U` fornece os usuários. O módulo `smbnt` testa a autenticação SMB, com dois logins concorrentes configurados por `-t 2`. A disponibilidade do módulo e a compatibilidade com o serviço dependem da versão e compilação das ferramentas. Um erro de negociação de protocolo não equivale a senha incorreta.

### Validação com smbclient

```bash
smbclient -L //192.168.56.102 -U msfadmin%msfadmin
```

A opção `-L` solicita a listagem de serviços/compartilhamentos. Verifique se houve autenticação com a conta indicada, sem acesso como convidado; a simples presença de uma lista não prova acesso a todos os compartilhamentos ou permissão de escrita. Clientes recentes podem recusar protocolos antigos usados pelo alvo. Registre essa limitação e mantenha qualquer ajuste de compatibilidade restrito ao laboratório.

A sintaxe solicitada inclui a senha na linha de comando, que pode ficar no histórico e na lista de processos. Em uma auditoria real, prefira informar a senha no prompt e proteja os registros.

## Medidas de Mitigação e Defesa (Blue Team)

| Vetor | Contramedidas |
| --- | --- |
| Todos os serviços | Exigir senhas longas, únicas e resistentes a adivinhação; remover credenciais padrão; bloquear senhas comuns; adotar gerenciador de senhas e privilégio mínimo. |
| Autenticação | Aplicar bloqueio temporário de conta (*Account Lockout Policy*), atrasos progressivos e monitoramento. Definir limiares considerando o risco de negação de serviço por bloqueios provocados. |
| Acesso remoto e web | Exigir MFA onde houver suporte, incluindo portais e caminhos de acesso administrativo. MFA não é um recurso universal dos protocolos legados. |
| FTP | Desativar FTP sem TLS; migrar para SFTP ou FTPS conforme a necessidade. Restringir origem na rede e remover contas e acessos anônimos desnecessários. |
| SMB | Desativar SMBv1 e acessos de convidado desnecessários; adotar SMB moderno, assinatura e criptografia conforme suporte; restringir 139/445 a segmentos autorizados. |
| Serviços com logs de autenticação | Implementar Fail2Ban ou mecanismo equivalente, com regras compatíveis com os logs, limites revisados e testes de bloqueio e desbloqueio. |
| Aplicações web | Aplicar rate limiting por conta e por origem, atrasos progressivos e WAF com regras de autenticação. Usar CAPTCHA baseado em risco e respostas que não revelem a existência da conta. |
| Sessões web | Usar HTTPS, cookies com atributos adequados, expiração de sessão e proteção CSRF. CSRF protege contra outra classe de ataque e não substitui controles contra adivinhação de senhas. |
| Detecção | Centralizar logs e alertar para muitas falhas por conta, uma senha testada contra vários usuários e sucesso após sequência de falhas. Correlacionar eventos entre serviços. |

Após aplicar controles no laboratório, repita apenas os testes autorizados e compare tentativas aceitas, falhas, bloqueios temporários e alertas. Registre versões das ferramentas, horário, alvo, comando, resultado observado e validação, removendo senhas e cookies de qualquer evidência compartilhada. Ao terminar, restaure o snapshot ou desligue as VMs vulneráveis.
