# 🚀 Guia de Início Rápido

Este guia ajudará você a executar o projeto em poucos minutos.

## ⚡ Instalação Rápida

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/ransomware-educacional.git
cd ransomware-educacional
```

### 2. Instale as Dependências

```bash
pip install -r requirements.txt
```

### 3. Execute o Encrypter

```bash
python encrypter.py
```

**Saída esperada:**

```
============================================================
🔒 RANSOMWARE EDUCACIONAL - ENCRYPTER
============================================================
⚠️  AVISO: Use apenas para fins educacionais!
============================================================

📝 Criando arquivo de teste: teste.txt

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

### 4. Execute o Decrypter

```bash
python decrypter.py
```

**Saída esperada:**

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

## 🎯 Testando com Seus Próprios Arquivos

### Modificar o Script

Edite o arquivo `encrypter.py` e altere a linha:

```python
test_file = "teste.txt"
```

Para:

```python
test_file = "seu_arquivo.txt"
```

### Executar

```bash
python encrypter.py
```

## 📊 Fluxo Completo

```
┌─────────────────────┐
│  Arquivo Original   │
│    teste.txt        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   encrypter.py      │
│  (Criptografa)      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Arquivo Cripto     │
│ teste.txt.encrypted │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   decrypter.py      │
│  (Descriptografa)   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Arquivo Original   │
│    teste.txt        │
│   (Restaurado)      │
└─────────────────────┘
```

## 🔧 Solução de Problemas

### Problema: "No module named 'pyaes'"

**Solução:**
```bash
pip install pyaes
```

### Problema: "File not found"

**Solução:**
- Certifique-se de estar no diretório correto
- Execute o `encrypter.py` primeiro

### Problema: "Permission denied"

**Solução:**
```bash
# Linux/Mac
chmod +x encrypter.py decrypter.py

# Ou execute com python explicitamente
python encrypter.py
```

## 💡 Dicas

1. **Sempre faça backup** de arquivos importantes antes de testar
2. **Use em ambiente controlado** (máquina virtual ou sandbox)
3. **Não teste em arquivos de sistema**
4. **Guarde a chave de criptografia** - sem ela, não é possível descriptografar

## 📚 Próximos Passos

- Leia o [README.md](README.md) completo
- Explore o código fonte
- Tente modificar a chave de criptografia
- Contribua com melhorias

## 🆘 Precisa de Ajuda?

- Abra uma [issue](https://github.com/seu-usuario/ransomware-educacional/issues)
- Consulte a [documentação completa](README.md)
- Entre em contato com o autor

---

**Pronto! Agora você está pronto para explorar o projeto! 🎉**
