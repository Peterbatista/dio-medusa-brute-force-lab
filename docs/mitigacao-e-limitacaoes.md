# Mitigação e Limitações — Laboratório Medusa

## Resumo de Riscos
- **Exposição de serviços legados:** FTP sem criptografia e SMBv1 ampliam a superfície de ataque e facilitam enumeração ou interceptação de credenciais.
- **Autenticação baseada apenas em senha:** contas sem MFA ficam vulneráveis a *brute force*, *password spraying* e *credential stuffing*.
- **Ausência de bloqueio ou limitação de taxa:** permite tentativas automatizadas contínuas contra endpoints de login (SSH, FTP, SMB e aplicações web).

## Controles de Mitigação e Hardening
1. **Autenticação Multifator (MFA):** priorizar métodos resistentes a *phishing* (FIDO2/WebAuthn ou autenticadores) em contas administrativas e remotas.
2. **Rate Limiting e Bloqueio (Fail2Ban / WAF):** limitar requisições por IP e por conta, aplicando *backoff* progressivo e bloqueio temporário.
3. **Política de Credenciais:** eliminar senhas padrão (ex.: `msfadmin`/`admin`), exigir comprimento/entropia e bloquear senhas vazadas conhecidas.
4. **Higiene de Protocolos e Rede:** desativar FTP em texto claro (migrar para SFTP/FTPS), desabilitar SMBv1 e segmentar redes de laboratório/gerência.
5. **Monitoramento e Detecção (SIEM):** correlacionar falhas de login distribuídas (sinal de *password spraying*), picos de HTTP `401/403` e origens anômalas.

## Limitações Técnicas Observadas
- **Controles anti-automação:** CAPTCHAs, WAFs e *tokens* anti-CSRF dinâmicos reduzem a eficácia de automações simples no Medusa.
- **Estabilidade do ambiente:** alta concorrência (`-T`) pode gerar falsos negativos, *timeouts* ou instabilidade em VMs de laboratório.
- **Restrições de rede no host:** limitações de adaptadores no VirtualBox exigem validação prévia de IP, rotas e isolamento antes dos testes.
