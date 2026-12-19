🌐 Laboratórios Práticos — Infraestrutura & Redes

Bem-vindo ao meu repositório dedicado a estudos práticos, arquitetura de conectividade e administração de firewalls em ambientes simulados de Redes de Computadores.
Este espaço documenta cenários corporativos desenvolvidos em bancadas virtualizadas, detalhando topologias, configurações via CLI/GUI, interoperabilidade entre fabricantes e validações de tráfego.
⚠️ Nota: Todas as topologias, endereçamentos IP e chaves pré-compartilhadas (PSK) documentados neste repositório pertencem exclusivamente a ambientes isolados de laboratório local.

📁 Índice de Laboratórios

• 01. VPN IPsec Site-to-Site Multi-vendor (FortiGate ↔ MikroTik)
	• Tecnologias: IPsec (IKEv2), ESP, PFS, NAT Exemption, Roteamento Estático
	• Topologia: Matriz (10.10.10.0/24) ↔ WAN (200.100.10.0/30) ↔ Filial (10.20.20.0/24)
	• Arquivos: 📄 Relatório MD • 📑 Guia & Evidências PDF

🛠 Ambiente & Ferramentas Utilizadas

• Virtualização & Emulação de Redes:
	• VMware Workstation (virtualização aninhada Intel VT-x/AMD-V)
	• EVE-NG Community Edition (imagens KVM/QEMU e Virtual PC Simulator — VPCS)
• Firewalls, Roteadores & Switching:
	• Fortinet FortiGate (FortiOS 7.4)
	• MikroTik Cloud Hosted Router — CHR (RouterOS 7.24)
	• Cisco IOS / Switching & Roteamento (base CCNA)
• Gerência, Acesso & Diagnóstico:
	• MobaXterm (SSH, Telnet e SFTP/SCP)
	• Comandos nativos de auditoria (diagnose vpn, /ip ipsec installed-sa, ICMP)
• Documentação Técnica:
	• Markdown e relatórios diagramados em PDF com evidências visuais e boas práticas para produção

🎯 Objetivo Profissional

Consolidar a experiência prática na operação de Infraestrutura de Redes, Conectividade Multi-unidade e Segurança de Perímetro, unindo troubleshooting avançado, alta disponibilidade e documentação estruturada para ambientes corporativos.
