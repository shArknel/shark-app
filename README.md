# 🦈 ShArk — Antivírus macabro + Terminal

ShArk é um app de segurança tudo-em-um pra Windows, com uma pegada macabra:
antivírus de rede, caçador de ameaças e um **terminal Kali (WSL) embutido**, com
guia de ferramentas de **ataque e defesa**. Tudo numa janela só.

## O que ele faz

**Defesa (vigia teu PC)**
- Monitor de tráfego em tempo real + zona de quarentena
- Firewall com auto-bloqueio de flood / DDoS
- Lista de ameaças (IPs maliciosos conhecidos) atualizável
- Caçador de **backdoor** (quem está escutando porta) e de **minerador** (CPU + rede)
- Blindagem **anti-ransomware** (com auto-matar opcional)
- Varredura de inicialização (o que liga junto com o Windows)
- Bloquear qualquer app de acessar a internet no firewall
- Gráfico de tráfego ao vivo
- Matar processo e checar assinatura

**Arsenal (terminal + estudo)**
- Terminal **Kali (WSL)** embutido, rodando de verdade
- Ferramentas de **ataque** (nmap, gobuster, ffuf, hydra, sqlmap, nikto...)
- Ferramentas de **defesa** (ufw, clamav, rkhunter, análise de arquivo...)
- Guia explicando pra que serve, como instalar e como usar cada ferramenta

## Como usar

1. Baixe o `ShArk.exe` na última **Release**
2. Abra e aprove o UAC (ele precisa de admin pro firewall funcionar)
3. Fechar a janela manda ele pra bandeja; clique no ícone pra trazer de volta

**Atualização automática:** na aba **Permitidos → Procurar atualização**, o app
checa aqui no GitHub e, se tiver versão nova, baixa e troca sozinho.

## Publicar uma nova versão (dono)

1. Suba o número da versão no código (`VERSAO`)
2. Compile o `ShArk.exe`
3. Crie uma **Release** com a tag `vX.Y.Z` e anexe o `ShArk.exe` (com esse nome exato)

Pronto — todos os apps instalados pegam a atualização sozinhos.

## Aviso

Ferramenta de **estudo** de cibersegurança. Use as ferramentas de ataque
**somente na sua própria rede/laboratório ou em alvos com autorização**.
Atacar sistema de terceiro sem permissão é crime (Lei 12.737/2012).
