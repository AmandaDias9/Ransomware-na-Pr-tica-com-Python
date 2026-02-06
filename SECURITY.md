# 🛡️ Guia de Segurança e Conceitos Técnicos

## 📚 Índice

1. [Conceitos de Criptografia](#conceitos-de-criptografia)
2. [Como Ransomwares Funcionam](#como-ransomwares-funcionam)
3. [Diferenças: Educacional vs Real](#diferenças-educacional-vs-real)
4. [Defesas Contra Ransomware](#defesas-contra-ransomware)
5. [Boas Práticas de Segurança](#boas-práticas-de-segurança)

---

## 🔐 Conceitos de Criptografia

### O que é Criptografia?

Criptografia é o processo de converter informações legíveis (texto plano) em um formato codificado (texto cifrado) que só pode ser lido por quem possui a chave correta.

```
TEXTO PLANO → [CRIPTOGRAFIA] → TEXTO CIFRADO
     ↑                              ↓
     └──────── [CHAVE] ──────────────┘
```

### Tipos de Criptografia

#### 1. Criptografia Simétrica

**Usada neste projeto**

- Mesma chave para criptografar e descriptografar
- Rápida e eficiente
- Problema: Compartilhamento seguro da chave

```python
# Exemplo
chave = b"minhachave123456"
texto_cifrado = encrypt(texto_plano, chave)
texto_decifrado = decrypt(texto_cifrado, chave)
```

**Algoritmos comuns:**
- AES (Advanced Encryption Standard) ✅ Usado aqui
- DES (Data Encryption Standard) - Obsoleto
- 3DES (Triple DES)
- Blowfish, Twofish

#### 2. Criptografia Assimétrica

**Não usado neste projeto (mais complexo)**

- Chave pública para criptografar
- Chave privada para descriptografar
- Mais lenta, mas mais segura para troca de chaves

```
CHAVE PÚBLICA → [CRIPTOGRAFA]
CHAVE PRIVADA → [DESCRIPTOGRAFA]
```

**Algoritmos comuns:**
- RSA
- ECC (Elliptic Curve Cryptography)
- DSA (Digital Signature Algorithm)

### AES - Advanced Encryption Standard

#### Características

- **Tamanho do Bloco:** 128 bits (16 bytes)
- **Tamanhos de Chave:** 128, 192 ou 256 bits
- **Neste projeto:** AES-128 (16 bytes)

#### Modos de Operação

| Modo | Descrição | Usado Aqui |
|------|-----------|------------|
| ECB | Electronic Codebook | ❌ |
| CBC | Cipher Block Chaining | ❌ |
| **CTR** | **Counter Mode** | **✅** |
| GCM | Galois/Counter Mode | ❌ |
| OFB | Output Feedback | ❌ |

**Por que CTR?**
- ✅ Paralelizável (rápido)
- ✅ Não precisa padding
- ✅ Pode criptografar dados de qualquer tamanho
- ✅ Simples de implementar

#### Como AES-CTR Funciona

```
CONTADOR: 1, 2, 3, 4, ...
         ↓
    [AES ENCRYPT]
         ↓
    KEY STREAM
         ↓
    [XOR com dados]
         ↓
   DADOS CIFRADOS
```

---

## 🦠 Como Ransomwares Funcionam

### Ciclo de Vida de um Ransomware Real

```
┌──────────────────────────────────────────────┐
│ 1. INFECÇÃO                                   │
│    • Email phishing                           │
│    • Download malicioso                       │
│    • Exploit de vulnerabilidade               │
└─────────────┬────────────────────────────────┘
              ▼
┌──────────────────────────────────────────────┐
│ 2. EXECUÇÃO                                   │
│    • Desativa antivírus                       │
│    • Eleva privilégios                        │
│    • Estabelece persistência                  │
└─────────────┬────────────────────────────────┘
              ▼
┌──────────────────────────────────────────────┐
│ 3. DESCOBERTA                                 │
│    • Mapeia drives locais                     │
│    • Identifica drives de rede                │
│    • Busca backups                            │
└─────────────┬────────────────────────────────┘
              ▼
┌──────────────────────────────────────────────┐
│ 4. CRIPTOGRAFIA                               │
│    • Gera chaves únicas                       │
│    • Criptografa arquivos                     │
│    • Delete cópias shadow                     │
└─────────────┬────────────────────────────────┘
              ▼
┌──────────────────────────────────────────────┐
│ 5. EXTORSÃO                                   │
│    • Exibe nota de resgate                    │
│    • Exige pagamento (geralmente Bitcoin)     │
│    • Ameaça deletar chaves                    │
└──────────────────────────────────────────────┘
```

### Componentes de um Ransomware Real

#### 1. Vetor de Ataque
- **Email Phishing:** 91% dos ataques começam aqui
- **RDP Exposto:** Acesso remoto não protegido
- **Exploits:** Vulnerabilidades não corrigidas
- **Downloads Maliciosos:** Software pirata, cracks

#### 2. Criptografia
- **Simétrica (AES):** Para arquivos (rápida)
- **Assimétrica (RSA):** Para proteger chaves AES
- **Híbrida:** Combinação de ambas (mais comum)

```
ARQUIVO → [AES] → ARQUIVO CIFRADO
            ↓
         CHAVE AES
            ↓
         [RSA Pública]
            ↓
    CHAVE AES CIFRADA
         (salva no arquivo)
```

#### 3. Comunicação C2 (Command & Control)
- Envia chaves para servidor do atacante
- Recebe comandos
- Reporta status

#### 4. Nota de Resgate
```
╔════════════════════════════════════════╗
║   SEUS ARQUIVOS FORAM CRIPTOGRAFADOS   ║
╠════════════════════════════════════════╣
║                                        ║
║  Todos os seus documentos, fotos,      ║
║  vídeos e bancos de dados foram        ║
║  criptografados.                       ║
║                                        ║
║  Para recuperar seus arquivos:         ║
║  1. Pague 0.5 BTC para: [endereço]     ║
║  2. Envie seu ID único: XXXX-YYYY      ║
║  3. Aguarde a chave de descriptografia ║
║                                        ║
║  ⏰ Você tem 72 horas!                 ║
║  ⚠️  Após isso, o preço dobra!        ║
║                                        ║
╚════════════════════════════════════════╝
```

---

## 🆚 Diferenças: Educacional vs Real

### Nosso Projeto (Educacional)

| Aspecto | Implementação |
|---------|---------------|
| **Objetivo** | Aprendizado |
| **Chave** | Hardcoded, visível |
| **Alvos** | Arquivo de teste único |
| **Persistência** | Nenhuma |
| **Ofuscação** | Nenhuma |
| **Comunicação** | Nenhuma |
| **Evasão** | Nenhuma |
| **Código** | Documentado, aberto |

### Ransomware Real (Malicioso)

| Aspecto | Implementação |
|---------|---------------|
| **Objetivo** | Extorsão financeira |
| **Chave** | Gerada aleatoriamente, enviada ao C2 |
| **Alvos** | Milhares de arquivos/extensões |
| **Persistência** | Registro, agendamento, reinício |
| **Ofuscação** | Código obfuscado, anti-debug |
| **Comunicação** | Servidor C2, Tor, criptografia |
| **Evasão** | Anti-VM, anti-sandbox, bypass AV |
| **Código** | Ofuscado, fechado, armadilhado |

### Técnicas Avançadas (NÃO implementadas aqui)

#### 1. Geração de Chaves
```python
# Ransomware real usa:
import os
from cryptography.hazmat.primitives.asymmetric import rsa

# Gera par de chaves RSA
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=4096
)
public_key = private_key.public_key()

# Gera chave AES aleatória
aes_key = os.urandom(32)  # 256 bits
```

#### 2. Extensões Alvejadas
```python
# Extensões comuns atacadas
TARGET_EXTENSIONS = [
    '.doc', '.docx', '.xls', '.xlsx', '.ppt', '.pptx',
    '.pdf', '.txt', '.jpg', '.jpeg', '.png', '.gif',
    '.mp4', '.avi', '.mp3', '.zip', '.rar', '.7z',
    '.sql', '.mdb', '.sln', '.php', '.asp', '.aspx',
    '.html', '.xml', '.psd', '.dwg', '.db', '.sqlite'
]
```

#### 3. Evasão de Detecção
```python
# Técnicas de evasão (NÃO USE!)
# - Verificar se está em VM
# - Delay antes de executar
# - Verificar depuradores
# - Bypass UAC
# - Desabilitar Windows Defender
```

---

## 🛡️ Defesas Contra Ransomware

### 1. Prevenção (Primeira Linha)

#### Backups (CRÍTICO!)
```
REGRA 3-2-1:
3 → Cópias dos dados
2 → Tipos de mídia diferentes
1 → Cópia offsite (fora do local)
```

**Ferramentas de Backup:**
- Windows: File History, Windows Backup
- Mac: Time Machine
- Linux: rsync, Duplicity
- Cloud: Google Drive, Dropbox, OneDrive
- Empresarial: Veeam, Acronis

#### Antivírus e EDR
- **Antivírus:** Detecta malware conhecido
- **EDR:** Detecta comportamento suspeito
- **XDR:** Detecção em múltiplas camadas

**Recomendações:**
- Windows Defender (gratuito, eficaz)
- Malwarebytes
- Kaspersky
- Bitdefender
- CrowdStrike (empresarial)

#### Atualizações
```bash
# Sempre manter atualizado:
✅ Sistema Operacional
✅ Navegadores
✅ Plugins (Java, Flash, etc.)
✅ Aplicativos
✅ Firmware
```

### 2. Detecção

#### Indicadores de Compromisso (IOCs)

**Comportamentais:**
- Alto uso de CPU sem razão
- Muitos arquivos sendo modificados rapidamente
- Extensões de arquivo estranhas (.encrypted, .locked)
- Processos desconhecidos rodando

**Rede:**
- Conexões para IPs suspeitos
- Tráfego para Tor
- Downloads de executáveis

#### Ferramentas de Monitoramento
```bash
# Windows
- Process Monitor (Sysinternals)
- Process Explorer
- Autoruns

# Linux
- htop
- iotop
- netstat
```

### 3. Resposta

#### Se Infectado

**❌ NÃO FAÇA:**
- ❌ Pagar o resgate (não garante recuperação)
- ❌ Reiniciar o computador (pode piorar)
- ❌ Tentar descriptografar sem conhecimento

**✅ FAÇA:**
1. **Isole imediatamente**
   - Desconecte da rede
   - Desligue WiFi
   - Remova cabos

2. **Documente**
   - Tire fotos da tela
   - Anote horários
   - Salve arquivos de log

3. **Identifique**
   - Qual ransomware?
   - Use [ID Ransomware](https://id-ransomware.malwarehunterteam.com/)
   - Procure por decryptors

4. **Reporte**
   - Polícia (crimes cibernéticos)
   - Empresa (se corporativo)
   - [No More Ransom](https://www.nomoreransom.org/)

5. **Recupere**
   - Use backups
   - Procure decryptors gratuitos
   - Consulte profissionais

### 4. Decryptors Gratuitos

Alguns ransomwares têm decryptors gratuitos:

**Sites confiáveis:**
- [No More Ransom](https://www.nomoreransom.org/)
- [Avast Decryption Tools](https://www.avast.com/ransomware-decryption-tools)
- [Kaspersky Decryptors](https://noransom.kaspersky.com/)
- [Emsisoft Decryptors](https://www.emsisoft.com/ransomware-decryption-tools/)

---

## 🔒 Boas Práticas de Segurança

### Para Usuários Domésticos

#### ✅ Essencial
1. **Backup Regular**
   - Semanal para documentos importantes
   - Mensal para fotos e vídeos
   - Teste restauração periodicamente

2. **Atualizações**
   - Ative atualizações automáticas
   - Não adie instalações de segurança

3. **Antivírus**
   - Mantenha um instalado e atualizado
   - Faça varreduras regulares

4. **Cautela**
   - Não clique em links suspeitos
   - Verifique remetentes de emails
   - Não baixe software pirata

#### 📧 Email Seguro
```
SINAIS DE PHISHING:

🚩 Urgência artificial ("Sua conta será bloqueada!")
🚩 Erros gramaticais
🚩 Remetente suspeito (paypa1.com vs paypal.com)
🚩 Links encurtados
🚩 Anexos inesperados (.exe, .scr, .zip)
🚩 Solicitação de credenciais
```

### Para Empresas

#### 🏢 Camadas de Proteção

```
┌─────────────────────────────────────┐
│ 1. PERÍMETRO                        │
│    • Firewall                       │
│    • IPS/IDS                        │
│    • Email Gateway                  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ 2. REDE                             │
│    • Segmentação                    │
│    • VPN                            │
│    • Monitoramento                  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ 3. ENDPOINT                         │
│    • EDR                            │
│    • Antivírus                      │
│    • Controle de aplicações         │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ 4. DADOS                            │
│    • Criptografia                   │
│    • DLP                            │
│    • Backup                         │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ 5. USUÁRIOS                         │
│    • Treinamento                    │
│    • MFA                            │
│    • Princípio do menor privilégio  │
└─────────────────────────────────────┘
```

#### 📋 Checklist Empresarial

- [ ] **Política de Backup**
  - [ ] Backup automático diário
  - [ ] Cópia offsite
  - [ ] Teste de restauração mensal
  - [ ] Backup imutável (WORM)

- [ ] **Segurança de Rede**
  - [ ] Firewall configurado
  - [ ] Segmentação de rede
  - [ ] Monitoramento 24/7
  - [ ] IDS/IPS ativo

- [ ] **Endpoints**
  - [ ] EDR em todos os dispositivos
  - [ ] Patches automáticos
  - [ ] Desabilitar macros do Office
  - [ ] AppLocker/Whitelisting

- [ ] **Acesso**
  - [ ] MFA obrigatório
  - [ ] VPN para acesso remoto
  - [ ] Princípio do menor privilégio
  - [ ] Revisão de acessos trimestral

- [ ] **Treinamento**
  - [ ] Awareness de segurança
  - [ ] Simulações de phishing
  - [ ] Procedimento de resposta a incidentes
  - [ ] Testes trimestrais

---

## 📚 Recursos Adicionais

### Artigos e Guias
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS Controls](https://www.cisecurity.org/controls)

### Ferramentas Gratuitas
- [Sysinternals Suite](https://docs.microsoft.com/sysinternals/)
- [Wireshark](https://www.wireshark.org/)
- [Autoruns](https://docs.microsoft.com/sysinternals/downloads/autoruns)
- [Process Monitor](https://docs.microsoft.com/sysinternals/downloads/procmon)

### Comunidades
- [r/cybersecurity](https://reddit.com/r/cybersecurity)
- [Bleeping Computer Forums](https://www.bleepingcomputer.com/forums/)
- [Malwarebytes Forums](https://forums.malwarebytes.com/)

---

## 🎓 Conclusão

**Lembre-se:**
- ✅ Ransomware é uma ameaça real e crescente
- ✅ Prevenção é mais barata que recuperação
- ✅ Backups são sua melhor defesa
- ✅ Educação é fundamental
- ✅ Nunca pague o resgate

**Este projeto educacional visa:**
- Ensinar como ransomwares funcionam
- Conscientizar sobre riscos
- Promover boas práticas
- Desenvolver profissionais de segurança

---

**Proteja-se e proteja os outros! 🛡️**
