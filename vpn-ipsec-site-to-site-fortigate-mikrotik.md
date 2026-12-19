# 🛡️ Laboratório 12 — VPN IPsec Site-to-Site Multi-Vendor (FortiGate & MikroTik CHR)

**Autor:** Anderson Yamashita Correa  
**Repositório:** [labs-seguranca-informacao](https://github.com/AndersonYamashitaCorrea/labs-seguranca-informacao)  
**Ambiente:** EVE-NG Community (VMware Workstation) • FortiOS v7.4.14 (KVM) • MikroTik RouterOS CHR v7.24.8 • VPCS  
**Foco de Análise:** Arquitetura de Perímetro, Criptografia em Trânsito (IPsec / IKEv2), Roteamento Estático, *NAT Exemption* e Interoperabilidade Multi-Vendor  

> ⚠️ **Aviso Legal e Ético:** Toda a topologia, endereçamento IP e configurações documentadas neste relatório foram executados exclusivamente em ambiente virtualizado e isolado de laboratório local para fins estritamente educacionais e de aprimoramento técnico defensivo. As chaves pré-compartilhadas e senhas apresentadas foram sanitizadas.

---

## 1. Objetivo e Visão Geral da Arquitetura

O objetivo deste laboratório é projetar, implementar e validar um túnel **VPN IPsec Site-to-Site** interligando duas redes locais distintas (**Matriz** e **Filial**) por meio de firewalls/roteadores de fabricantes diferentes (**FortiGate** e **MikroTik CHR**), simulando um cenário corporativo multi-vendor real dentro do **EVE-NG Community**.

### Topologia Lógica e Endereçamento IP

```text
[Host Matriz: VPCS] 10.10.10.10/24 (GW: 10.10.10.1)
         │ (eth0)
     [Net4: LAN-Matriz]
         │ (port3: 10.10.10.1/24)
┌─────────────────────────┐
│   FortiGate-VM (Matriz) │──(port1: DHCP 192.168.204.129)──► [Management / GUI]
└─────────────────────────┘
         │ (port2: 200.100.10.1/30)
     [Net2: WAN Simulada] ═══════════[ Túnel IPsec IKEv2 / ESP ]═══════════
         │ (ether1: 200.100.10.2/30)
┌─────────────────────────┐
│  MikroTik CHR (Filial)  │──(ether3: 192.168.204.131/24)───► [Management / SSH]
└─────────────────────────┘
         │ (ether2: 10.20.20.1/24)
     [Net3: LAN-Filial]
         │ (eth0)
[Host Filial: VPCS] 10.20.20.10/24 (GW: 10.20.20.1)
```

| Equipamento / Segmento | Função no Laboratório | Interface | Endereço IP / Máscara | Observações Técnicas |
| :--- | :--- | :--- | :--- | :--- |
| **Host Matriz (VPCS)** | Estação de teste LAN Matriz | `eth0` | `10.10.10.10/24` | Gateway: `10.10.10.1` |
| **FortiGate-VM (Matriz)** | Gateway VPN Matriz (FortiOS 7.4.14) | `port1`<br>`port2`<br>`port3` | `192.168.204.129/24`<br>`200.100.10.1/30`<br>`10.10.10.1/24` | `port1`: Gerência HTTPS/SSH<br>`port2`: Interface WAN<br>`port3`: Interface LAN Matriz |
| **MikroTik CHR (Filial)** | Gateway VPN Filial (RouterOS 7.24.8) | `ether1`<br>`ether2`<br>`ether3` | `200.100.10.2/30`<br>`10.20.20.1/24`<br>`192.168.204.131/24` | `ether1`: Interface WAN<br>`ether2`: Interface LAN Filial<br>`ether3`: Gerência SSH |
| **Host Filial (VPCS)** | Estação de teste LAN Filial | `eth0` | `10.20.20.10/24` | Gateway: `10.20.20.1` |

---

## 2. Preparação do Ambiente Virtualizado (EVE-NG)

1. **Virtualização Aninhada (Nested VT-x/AMD-V):** Habilitada na VM do EVE-NG no VMware Workstation (`Virtualize Intel VT-x/EPT or AMD-V/RVI`) para permitir aceleração KVM/QEMU nativa aos nós virtuais.
2. **Importação da Imagem FortiGate KVM:**
   ```bash
   mkdir -p /opt/unetlab/addons/qemu/fortinet-FGT-7.4.14
   # Envio e renomeação do disco para virtioa.qcow2
   /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
   ```
3. **Importação e Conversão da Imagem MikroTik CHR:**
   ```bash
   mkdir -p /opt/unetlab/addons/qemu/mikrotik-7.24.8
   qemu-img convert -f raw -O qcow2 chr.img hda.qcow2
   rm chr.img
   /opt/unetlab/wrappers/unl_wrapper -a fixpermissions
   ```

---

## 3. Parâmetros Criptográficos Negociados (IKEv2 / IPsec)

Para garantir interoperabilidade total entre o **FortiOS** (operando em modo de licença *Evaluation* permanente, que restringe a suíte de cifragem simétrica a `DES`) e o **MikroTik RouterOS**, ambas as pontas foram alinhadas com parâmetros idênticos nas Fases 1 e 2:

| Parâmetro | Fase 1 (IKEv2 SA) | Fase 2 (IPsec Child SA / ESP) | Função de Segurança |
| :--- | :--- | :--- | :--- |
| **Versão do Protocolo** | IKEv2 | ESP (Tunnel Mode) | Negociação autenticada e encapsulamento IP |
| **Criptografia** | `DES` | `DES` | Confidencialidade do payload *(ajuste de lab para licença trial FortiGate)* |
| **Integridade / Hash** | `SHA-256` | `SHA-256` | Garantia de integridade e autenticação de mensagem (HMAC) |
| **Grupo Diffie-Hellman** | `Group 14 (modp2048)` | `PFS Group 14 (modp2048)` | Troca segura de chaves e *Perfect Forward Secrecy* |
| **Autenticação** | Pre-Shared Key (PSK) | — | Autenticação mútua entre os peers (`<REDACTED_PSK>`) |
| **Tempo de Vida (Lifetime)** | `86400s` (24h) | `3600s` (1h) | Rotação periódica de chaves de sessão (*Rekey*) |
| **Proxy IDs / Selectors** | — | `10.10.10.0/24` ↔ `10.20.20.0/24` | Sub-redes autorizadas a trafegar pelo túnel |

---

## 4. Configuração Passo a Passo — Ponta Matriz (FortiGate CLI)

### 4.1. Endereçamento das Interfaces
```text
config system interface
    edit "port2"
        set mode static
        set ip 200.100.10.1 255.255.255.252
        set allowaccess ping
        set alias "WAN"
    next
    edit "port3"
        set mode static
        set ip 10.10.10.1 255.255.255.0
        set allowaccess ping
        set alias "LAN-Matriz"
    next
end
```

### 4.2. Túnel IPsec (Fase 1 e Fase 2)
```text
config vpn ipsec phase1-interface
    edit "VPN-Filial"
        set interface "port2"
        set ike-version 2
        set peertype any
        set net-device disable
        set proposal des-sha256
        set dhgrp 14
        set nattraversal disable
        set remote-gw 200.100.10.2
        set psksecret <REDACTED_PSK>
    next
end

config vpn ipsec phase2-interface
    edit "VPN-Filial"
        set phase1name "VPN-Filial"
        set proposal des-sha256
        set dhgrp 14
        set auto-negotiate enable
        set src-subnet 10.10.10.0 255.255.255.0
        set dst-subnet 10.20.20.0 255.255.255.0
    next
end
```

### 4.3. Roteamento Estático e Políticas de Firewall (Sem NAT)
```text
config router static
    edit 1
        set dst 10.20.20.0 255.255.255.0
        set device "VPN-Filial"
    next
end

config firewall policy
    edit 1
        set name "LAN-para-VPN"
        set srcintf "port3"
        set dstintf "VPN-Filial"
        set action accept
        set srcaddr "all"
        set dstaddr "all"
        set schedule "always"
        set service "ALL"
    next
    edit 2
        set name "VPN-para-LAN"
        set srcintf "VPN-Filial"
        set dstintf "port3"
        set action accept
        set srcaddr "all"
        set dstaddr "all"
        set schedule "always"
        set service "ALL"
    next
end
```

---

## 5. Configuração Passo a Passo — Ponta Filial (MikroTik RouterOS CLI)

### 5.1. Interfaces e Roteamento Base
```routeros
/ip address
add address=200.100.10.2/30 interface=ether1 comment="WAN"
add address=10.20.20.1/24 interface=ether2 comment="LAN-Filial"
add address=192.168.204.131/24 interface=ether3 comment="Gerencia"

/ip route
add dst-address=10.10.10.0/24 gateway=ether1 comment="Rota-VPN-Matriz"
```
> **Nota Arquitetural (RouterOS Policy-Based IPsec):** No MikroTik, a rota estática apontando para o gateway WAN (`ether1`) é necessária para que o pacote destinado à rede `10.10.10.0/24` passe pela etapa de decisão de roteamento (*Routing Decision*) antes de ser interceptado e encapsulado pela política IPsec.

### 5.2. Perfil, Peer, Identidade, Proposta e Política IPsec
```routeros
/ip ipsec profile
add name=prof-fortigate hash-algorithm=sha256 enc-algorithm=des dh-group=modp2048 lifetime=1d

/ip ipsec peer
add name=peer-fortigate address=200.100.10.1/32 local-address=200.100.10.2 exchange-mode=ike2 profile=prof-fortigate

/ip ipsec identity
add peer=peer-fortigate auth-method=pre-shared-key secret="<REDACTED_PSK>"

/ip ipsec proposal
add name=prop-fortigate auth-algorithms=sha256 enc-algorithms=des lifetime=1h pfs-group=modp2048

/ip ipsec policy
add peer=peer-fortigate tunnel=yes src-address=10.20.20.0/24 dst-address=10.10.10.0/24 proposal=prop-fortigate
```

### 5.3. Exceção de NAT (*NAT Exemption*) e Filtro de Firewall
```routeros
/ip firewall nat
add chain=srcnat src-address=10.20.20.0/24 dst-address=10.10.10.0/24 action=accept place-before=0 comment="Bypass NAT VPN"

/ip firewall filter
add chain=forward src-address=10.10.10.0/24 dst-address=10.20.20.0/24 action=accept
add chain=forward src-address=10.20.20.0/24 dst-address=10.10.10.0/24 action=accept
```

---

## 6. Validação de Conectividade e Auditoria de SAs

### 6.1. Verificação das Security Associations (SAs) no MikroTik
```text
[admin@CHR] > /ip ipsec installed-sa print
Flags: S - SEEN-TRAFFIC; E - ESP
#   SPI         STATE   SRC-ADDRESS    DST-ADDRESS    AUTH-ALGORITHM  ENC-ALGORITHM  ENC-KEY-SIZE
0 SE 0xD4603398 mature  200.100.10.1   200.100.10.2   sha256          des                      64
1 E  0xAFF7EE4  mature  200.100.10.2   200.100.10.1   sha256          des                      64
```

### 6.2. Teste de Conectividade Bidirecional (VPCS)
* **Matriz (`10.10.10.10`) → Filial (`10.20.20.10`):**
  ```text
  VPCS> ping 10.20.20.10
  84 bytes from 10.20.20.10 icmp_seq=1 ttl=62 time=13.204 ms
  84 bytes from 10.20.20.10 icmp_seq=2 ttl=62 time=1.796 ms
  84 bytes from 10.20.20.10 icmp_seq=3 ttl=62 time=1.372 ms
  ```
* **Filial (`10.20.20.10`) → Matriz (`10.10.10.10`):**
  ```text
  VPCS> ping 10.10.10.10
  84 bytes from 10.10.10.10 icmp_seq=1 ttl=62 time=2.778 ms
  84 bytes from 10.10.10.10 icmp_seq=2 ttl=62 time=7.208 ms
  84 bytes from 10.10.10.10 icmp_seq=3 ttl=62 time=2.355 ms
  ```

---

## 7. Recomendações de Hardening para Ambiente de Produção

Em ambientes corporativos licenciados (sem as limitações da licença *Evaluation* de laboratório), recomenda-se aplicar os seguintes controles:

1. **Substituir `DES` por Criptografia Moderna (AEAD):** Utilizar **`AES-256-GCM`** ou **`AES-256-CBC` + `SHA-256`/`SHA-384`**, pois o algoritmo `DES` (56/64 bits) é obsoleto e vulnerável a ataques de força bruta.
2. **Fortalecer Troca de Chaves (Diffie-Hellman):** Priorizar grupos baseados em curvas elípticas (**DH Group 19 / ECP256** ou **Group 20 / ECP384**) ou módulos inteiros robustos (**Group 14 / 2048 bits** ou **Group 15 / 3072 bits**) com **PFS** habilitado na Fase 2.
3. **Autenticação por Certificados Digitais (PKI):** Substituir *Pre-Shared Keys* (PSK) por certificados X.509 emitidos por uma Autoridade Certificadora interna sempre que possível, facilitando a revogação e rotação de credenciais.
4. **Princípio do Menor Privilégio nas Políticas de Firewall:** Substituir `srcaddr: all`, `dstaddr: all` e `service: ALL` por objetos de endereço específicos das sub-redes autorizadas e portas estritamente necessárias ao negócio, ativando **UTM/IPS** e **Log de Tráfego** (*Log Allowed Traffic*).
5. **Dead Peer Detection (DPD) e Monitoramento:** Manter o **DPD** ativo (`on-idle` ou `on-demand`) em ambas as pontas para detectar quedas silenciosas do túnel e forçar a renegociação automática.

---

© 2026 Anderson Yamashita Correa — Documentação Técnica de Laboratório de Segurança da Informação.
