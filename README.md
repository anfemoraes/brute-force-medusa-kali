# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO**, com foco em auditoria de segurança e estudo de medidas de mitigação em um laboratório local e isolado.

> **Aviso legal:** O conteúdo é destinado exclusivamente a ambientes próprios, isolados e explicitamente autorizados. Não teste credenciais nem execute ferramentas contra sistemas ou redes de terceiros. Este README documenta os objetivos e controles do laboratório; não inclui comandos operacionais para automatizar tentativas de login.

## Objetivos

- Compreender, em nível conceitual, os riscos de tentativas repetidas de autenticação e de *password spraying*.
- Avaliar como serviços FTP, aplicações web de treinamento e SMB podem ser expostos a falhas de autenticação.
- Documentar medidas de prevenção, detecção e resposta.
- Organizar evidências obtidas somente em um laboratório autorizado, sem publicar credenciais, cookies, tokens ou dados pessoais.

## Ambiente do laboratório

- **Hipervisor:** VirtualBox, com rede *Host-Only* ou rede interna sem rota para redes externas.
- **Máquina de análise:** Kali Linux, com ferramentas de inventário e análise instaladas a partir de fontes oficiais.
- **Alvos de treinamento:** Metasploitable 2 e DVWA, em instâncias locais intencionalmente vulneráveis.
- **Serviços em escopo:** FTP, aplicação web DVWA e SMB.

Antes de qualquer avaliação, confirme que as VMs estão na rede isolada, que os endereços pertencem ao laboratório e que não há encaminhamento de portas para a Internet. Use apenas contas e dados fictícios criados para o exercício.

## Estrutura sugerida

```text
brute-force-medusa-kali/
├── README.md
├── evidence/        # Capturas sanitizadas, adicionadas pelo autor
└── notes/           # Observações e resultados sem segredos
```

Não publique listas de senhas reutilizáveis, senhas encontradas, identificadores de sessão ou capturas que revelem informações sensíveis.

## Roteiro de avaliação defensiva

### 1. Preparação e inventário

1. Configure as VMs em uma rede isolada e registre o escopo autorizado.
2. Identifique os serviços habilitados no alvo usando ferramentas de inventário em modo não intrusivo.
3. Registre somente os serviços necessários ao exercício e desative os demais.
4. Capture evidências sanitizadas do inventário, sem endereços públicos ou dados de terceiros.

### 2. Controles de autenticação

Para cada serviço do laboratório, revise a configuração e verifique, com contas fictícias e testes manuais de baixa frequência, se os controles esperados estão ativos:

- senhas padrão e contas desnecessárias foram removidas ou desabilitadas;
- existe limitação de tentativas e atraso progressivo;
- bloqueios temporários e alertas são gerados conforme a política definida;
- os registros distinguem falhas repetidas por conta, origem e período;
- aplicações web protegem sessões e não expõem tokens em capturas ou relatórios;
- serviços legados e protocolos sem criptografia estão desativados ou restritos.

Não execute campanhas automatizadas de tentativa de credenciais. Para demonstrar os controles, prefira testes manuais limitados ou eventos de autenticação simulados pelos mecanismos de teste do próprio serviço.

### 3. Cenários observados

**FTP:** Avalie se o serviço é realmente necessário, se o acesso anônimo está desabilitado e se a organização planeja substituir FTP sem criptografia por uma alternativa segura. Registre a configuração e os eventos de falha observados, sem compartilhar credenciais.

**DVWA:** Mantenha a aplicação acessível somente na rede isolada. Compare os controles de autenticação configurados nos níveis de treinamento e verifique se tentativas inválidas são limitadas e registradas. Use contas fictícias; não publique cookies, valores de `PHPSESSID` ou tokens CSRF.

**SMB:** Verifique se versões legadas estão desabilitadas, se o compartilhamento e as permissões seguem o menor privilégio e se os logs permitem detectar falhas repetidas distribuídas entre contas. Não teste senhas reais nem enumere contas fora do alvo de laboratório.

### 4. Registro de resultados

Para cada cenário, documente:

- data, escopo e configuração de rede isolada;
- controles habilitados e comportamento observado;
- evidência sanitizada, sem senhas, cookies, tokens ou dados pessoais;
- risco identificado, recomendação e responsável pela correção.

**Resultado:** _(preencha com observações não sensíveis do seu próprio laboratório)_

## Recomendações de mitigação

| Medida | Como reduz o risco |
| :--- | :--- |
| **Senhas únicas e fortes** | Reduz a probabilidade de sucesso com credenciais padrão ou previsíveis. |
| **Autenticação multifator (MFA)** | Acrescenta uma verificação além da senha. |
| **Limitação de tentativas** | Reduz a taxa de falhas por conta e origem; aplique bloqueios temporários com cuidado para evitar negação de serviço contra usuários legítimos. |
| **Redução da superfície de ataque** | Desabilita serviços desnecessários e restringe acessos administrativos por firewall ou VPN. |
| **Protocolos seguros** | Substitui FTP sem criptografia e desativa SMBv1 quando possível. |
| **Monitoramento e resposta** | Centraliza logs e alerta sobre picos de falhas, padrões distribuídos e alterações suspeitas de autenticação. |
| **Proteção de sessões** | Usa cookies `HttpOnly`, `Secure` e `SameSite` quando aplicável; evita registrar ou compartilhar tokens. |

## Referências

- [Kali Linux – site oficial](https://www.kali.org/)
- [Medusa – repositório oficial](https://github.com/jmk-foofus/medusa)
- [DVWA – Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap – documentação oficial](https://nmap.org/docs.html)

## Projeto complementar: malware simulado em Python

Também inclui um laboratório seguro de ransomware e keylogger em [`malware-simulation-python/`](malware-simulation-python/). Os exemplos usam somente arquivos fictícios, exigem consentimento explícito e adicionam controles para evitar a alteração de diretórios externos. Consulte o README específico para execução e reflexão sobre defesa.
