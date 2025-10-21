# Relatório — Entendendo Desafio (Entrega Manual)

## Objetivo
- Demonstrar ataques de força bruta em ambiente controlado (FTP, DVWA, SMB).

## Ambiente
- Kali Linux (VM): 192.168.56.102
- Metasploitable2 (VM): 192.168.56.101
- Host-only network; snapshots foram criados antes dos testes.

## Ferramentas utilizadas
- nmap, ftp, curl, smbclient, medusa (se disponível)
- Wordlists: wordlists/users.txt e wordlists/passwords_small.txt

## Procedimentos
1. Recon: nmap → logs/nmap_initial.txt
2. FTP: medusa (ou tentativas manuais com ftp) → logs/medusa_ftp.log ou logs/manual_ftp_attempt.txt
3. DVWA: testes com curl em loop → logs/dvwa_bruteforce_manual.log
4. SMB: enumeração com enum4linux / smbclient → logs/enum4linux_output.txt ; spraying manual → logs/smb_spray_manual.log

## Resultados
- Liste aqui credenciais encontradas (Serviço | Usuário | Senha | Data/Hora | Evidência)
  - Exemplo: FTP | ftp | toor | 2025-10-21 09:10 | logs/medusa_ftp.log + images/screenshot_ftp.png

## Recomendações de mitigação
- Implementar bloqueio de conta após N tentativas
- Rate limiting / WAF para formulários web
- Implementar MFA em serviços sensíveis
- Senhas fortes e políticas de renovações
- Monitoramento e alertas para padrões de brute force

## Evidências anexas
- logs/* e images/*