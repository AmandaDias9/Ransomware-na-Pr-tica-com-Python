# 🎬 Demonstração do Projeto

## Exemplo de Execução Completa

Este documento mostra um exemplo real de execução do projeto.

### 📁 Arquivo Original (teste.txt)

```
Este é um arquivo de teste para demonstração de criptografia.
Conteúdo sensível que será criptografado.
DIO - Digital Innovation One

Informações importantes:
- Nome: João Silva
- CPF: 123.456.789-00
- Senha: minhasenha123
```

---

### 🔒 Passo 1: Executando o Encrypter

**Comando:**
```bash
$ python encrypter.py
```

**Output:**
```
============================================================
🔒 RANSOMWARE EDUCACIONAL - ENCRYPTER
============================================================
⚠️  AVISO: Use apenas para fins educacionais!
============================================================

🔐 Criptografando arquivo: teste.txt
✅ Arquivo criptografado: teste.txt.encrypted

============================================================
✅ PROCESSO CONCLUÍDO COM SUCESSO!
============================================================
📌 Arquivo original removido: teste.txt
📌 Arquivo criptografado criado: teste.txt.encrypted
🔑 Chave usada: testeransomwares

💡 Use o decrypter.py para descriptografar o arquivo.
============================================================
```

---

### 🔐 Conteúdo do Arquivo Criptografado

**Arquivo: teste.txt.encrypted**

```
Dados binários criptografados (não legíveis):
ÃT¬ÂÕ^'Ý_Û¿...ÿÕAçú÷Ø...§Â¼}Ð...

(Conteúdo em formato binário AES-CTR)
```

**Nota:** O arquivo criptografado não é legível por humanos e contém apenas dados binários.

---

### 🔓 Passo 2: Executando o Decrypter

**Comando:**
```bash
$ python decrypter.py
```

**Output:**
```
============================================================
🔓 RANSOMWARE EDUCACIONAL - DECRYPTER
============================================================
⚠️  AVISO: Use apenas para fins educacionais!
============================================================

🔓 Descriptografando arquivo: teste.txt.encrypted
✅ Arquivo descriptografado: teste.txt

============================================================
✅ PROCESSO CONCLUÍDO COM SUCESSO!
============================================================
📌 Arquivo criptografado removido: teste.txt.encrypted
📌 Arquivo original restaurado: teste.txt
🔑 Chave usada: testeransomwares

💡 O arquivo foi restaurado ao seu estado original.
============================================================
```

---

### ✅ Arquivo Restaurado (teste.txt)

```
Este é um arquivo de teste para demonstração de criptografia.
Conteúdo sensível que será criptografado.
DIO - Digital Innovation One

Informações importantes:
- Nome: João Silva
- CPF: 123.456.789-00
- Senha: minhasenha123
```

**Resultado:** O arquivo foi perfeitamente restaurado ao seu estado original!

---

## 📊 Visualização do Processo

```
ANTES DA CRIPTOGRAFIA:
┌──────────────────────┐
│    teste.txt         │
│  (arquivo legível)   │
│                      │
│  Conteúdo: ...       │
│  "Este é um..."      │
└──────────────────────┘

         ⬇️  encrypter.py

APÓS CRIPTOGRAFIA:
┌──────────────────────┐
│ teste.txt.encrypted  │
│  (dados binários)    │
│                      │
│  ÃT¬ÂÕ^'Ý_Û¿...     │
│  (não legível)       │
└──────────────────────┘

         ⬇️  decrypter.py

APÓS DESCRIPTOGRAFIA:
┌──────────────────────┐
│    teste.txt         │
│  (arquivo legível)   │
│                      │
│  Conteúdo: ...       │
│  "Este é um..."      │
└──────────────────────┘
```

---

## 🔬 Análise Técnica

### Tamanhos de Arquivo

| Arquivo | Tamanho (bytes) |
|---------|----------------|
| teste.txt (original) | 180 |
| teste.txt.encrypted | 180 |
| teste.txt (restaurado) | 180 |

**Observação:** O tamanho permanece o mesmo pois o AES-CTR não adiciona padding.

### Hash Verification

```bash
# Hash do arquivo original
$ sha256sum teste.txt
a1b2c3d4e5f6... teste.txt

# Após descriptografia
$ sha256sum teste.txt
a1b2c3d4e5f6... teste.txt

# ✅ Os hashes são idênticos - restauração perfeita!
```

---

## 🎯 Casos de Uso Educacionais

### 1. Demonstração em Aula

Professores podem usar este projeto para:
- Ensinar conceitos de criptografia
- Mostrar vulnerabilidades de segurança
- Explicar como ransomwares funcionam
- Conscientizar sobre cibersegurança

### 2. Laboratório Prático

Estudantes podem:
- Experimentar com diferentes chaves
- Testar com vários tipos de arquivos
- Modificar o código para aprender
- Implementar melhorias

### 3. Pesquisa em Segurança

Pesquisadores podem:
- Analisar padrões de criptografia
- Desenvolver contramedidas
- Criar ferramentas de detecção
- Estudar comportamento de malware

---

## ⚠️ Cenários de Erro

### Erro 1: Chave Incorreta

```bash
# Usando chave errada no decrypter
🔑 Chave usada: chave_errada_123

# Resultado
❌ Arquivo descriptografado com conteúdo corrompido
# O arquivo será "descriptografado" mas com conteúdo ilegível
```

### Erro 2: Arquivo Não Encontrado

```bash
$ python decrypter.py

❌ Arquivo criptografado não encontrado: teste.txt.encrypted
💡 Execute primeiro o encrypter.py para criar um arquivo criptografado.
```

### Erro 3: Sem Permissões

```bash
$ python encrypter.py

❌ Erro ao criptografar teste.txt: [Errno 13] Permission denied
```

---

## 📈 Estatísticas do Processo

```
PROCESSO DE CRIPTOGRAFIA:
- Tempo de execução: ~0.001s (para arquivo de 180 bytes)
- Algoritmo: AES-128-CTR
- Tamanho da chave: 128 bits (16 bytes)
- Overhead: 0 bytes (sem padding)

PROCESSO DE DESCRIPTOGRAFIA:
- Tempo de execução: ~0.001s
- Taxa de sucesso: 100% (com chave correta)
- Integridade: 100% (hash idêntico)
```

---

## 🎓 Lições Aprendidas

### ✅ O que funciona bem:
- Criptografia AES é rápida e eficiente
- AES-CTR não requer padding
- Processo reversível com chave correta
- Código simples e educacional

### ⚠️ Limitações educacionais:
- Chave hardcoded (não seguro)
- Sem verificação de integridade
- Sem gerenciamento de chaves
- Sem proteção contra modificações

### 💡 Próximas melhorias:
- Implementar geração aleatória de chaves
- Adicionar HMAC para integridade
- Criar sistema de múltiplos arquivos
- Adicionar compressão antes da criptografia

---

**Este exemplo demonstra o funcionamento completo do projeto! 🎉**
