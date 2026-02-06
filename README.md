# 🔒 Ransomware Educacional em Python

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-Educational-green.svg)
![Status](https://img.shields.io/badge/Status-Concluído-success.svg)

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Aviso Legal](#aviso-legal)
- [Objetivos de Aprendizagem](#objetivos-de-aprendizagem)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Funciona](#como-funciona)
- [Instalação](#instalação)
- [Uso](#uso)
- [Conceitos Técnicos](#conceitos-técnicos)
- [Melhorias Implementadas](#melhorias-implementadas)
- [Possíveis Expansões](#possíveis-expansões)
- [Contribuindo](#contribuindo)
- [Autor](#autor)
- [Licença](#licença)

---

## 🎯 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio da **Digital Innovation One (DIO)** e tem como objetivo demonstrar, de forma **educacional e ética**, o funcionamento básico de um ransomware através da implementação de scripts de criptografia e descriptografia de arquivos usando Python.

O projeto consiste em dois scripts principais:
- **encrypter.py**: Criptografa arquivos usando o algoritmo AES
- **decrypter.py**: Descriptografa arquivos previamente criptografados

> ⚠️ **IMPORTANTE**: Este projeto foi criado exclusivamente para fins educacionais e de aprendizagem em segurança cibernética. O uso malicioso deste código é ilegal e antiético.

---

## ⚖️ Aviso Legal

```
⚠️ AVISO LEGAL E ÉTICO

Este projeto é estritamente educacional e foi desenvolvido para:
✅ Demonstrar conceitos de criptografia
✅ Ensinar sobre segurança da informação
✅ Conscientizar sobre ameaças cibernéticas

PROIBIÇÕES:
❌ Uso em sistemas sem autorização explícita
❌ Distribuição com fins maliciosos
❌ Aplicação em ambientes de produção
❌ Qualquer uso que viole leis de crimes cibernéticos

O desenvolvedor não se responsabiliza por uso inadequado deste código.
Use apenas em ambientes controlados e para fins de aprendizado.
```

---

## 🎓 Objetivos de Aprendizagem

Ao concluir este projeto, você será capaz de:

- ✅ **Compreender** os fundamentos de criptografia simétrica
- ✅ **Implementar** algoritmos de criptografia (AES) em Python
- ✅ **Manipular** arquivos usando Python (leitura, escrita, remoção)
- ✅ **Aplicar** boas práticas de programação e documentação
- ✅ **Utilizar** o GitHub para versionamento de código
- ✅ **Entender** como ransomwares funcionam para melhor proteção
- ✅ **Desenvolver** consciência sobre segurança cibernética

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| Python | 3.8+ | Linguagem de programação principal |
| pyaes | 1.6.1 | Biblioteca para criptografia AES |
| pathlib | - | Manipulação de caminhos de arquivos |
| os | - | Operações do sistema operacional |

---

## 📁 Estrutura do Projeto

```
ransomware-educacional/
│
├── encrypter.py          # Script de criptografia
├── decrypter.py          # Script de descriptografia
├── README.md             # Documentação do projeto
├── requirements.txt      # Dependências do projeto
├── .gitignore           # Arquivos ignorados pelo Git
└── images/              # Capturas de tela (opcional)
    ├── encryption.png
    └── decryption.png
```

---

## 🔍 Como Funciona

### Processo de Criptografia

```mermaid
graph LR
    A[Arquivo Original] --> B[Leitura do Arquivo]
    B --> C[Criptografia AES-CTR]
    C --> D[Salvar Arquivo.encrypted]
    D --> E[Remover Arquivo Original]
```

1. **Leitura**: O arquivo original é lido em modo binário
2. **Criptografia**: Os dados são criptografados usando AES-CTR com chave de 16 bytes
3. **Salvamento**: O arquivo criptografado é salvo com extensão `.encrypted`
4. **Remoção**: O arquivo original é removido

### Processo de Descriptografia

```mermaid
graph LR
    A[Arquivo.encrypted] --> B[Leitura do Arquivo]
    B --> C[Descriptografia AES-CTR]
    C --> D[Salvar Arquivo Original]
    D --> E[Remover Arquivo.encrypted]
```

1. **Leitura**: O arquivo criptografado é lido
2. **Descriptografia**: Os dados são descriptografados usando a mesma chave
3. **Restauração**: O arquivo original é restaurado
4. **Limpeza**: O arquivo criptografado é removido

---

## 💻 Instalação

### Pré-requisitos

- Python 3.8 ou superior instalado
- pip (gerenciador de pacotes Python)
- Git (opcional, para clonar o repositório)

### Passo a Passo

1. **Clone o repositório** (ou faça download do código):

```

2. **Crie um ambiente virtual** (recomendado):

```bash
# Linux/Mac
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

3. **Instale as dependências**:

```bash
pip install pyaes
```

Ou usando o arquivo requirements.txt:

```bash
pip install -r requirements.txt
```

---

## 🚀 Uso

### Criptografando um Arquivo

1. Execute o script de criptografia:

```bash
python encrypter.py
```

2. O script irá:
   - Criar um arquivo de teste `teste.txt` (se não existir)
   - Criptografar o arquivo
   - Remover o arquivo original
   - Criar `teste.txt.encrypted`

**Saída esperada:**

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

### Descriptografando um Arquivo

1. Execute o script de descriptografia:

```bash
python decrypter.py
```

2. O script irá:
   - Ler o arquivo `teste.txt.encrypted`
   - Descriptografar o conteúdo
   - Restaurar o arquivo original `teste.txt`
   - Remover o arquivo criptografado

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

---

## 🔐 Conceitos Técnicos

### AES (Advanced Encryption Standard)

O **AES** é um algoritmo de criptografia simétrica amplamente utilizado e considerado seguro. Neste projeto, utilizamos:

- **Modo de Operação**: CTR (Counter Mode)
- **Tamanho da Chave**: 128 bits (16 bytes)
- **Tipo**: Criptografia simétrica (mesma chave para criptografar e descriptografar)

### Por que AES-CTR?

- ✅ **Seguro**: Amplamente testado e aprovado
- ✅ **Rápido**: Permite paralelização
- ✅ **Eficiente**: Não requer padding
- ✅ **Versátil**: Funciona bem com dados de qualquer tamanho

### Estrutura do Código

```python
# Exemplo de criptografia
aes = pyaes.AESModeOfOperationCTR(key)
crypto_data = aes.encrypt(file_data)

# Exemplo de descriptografia
aes = pyaes.AESModeOfOperationCTR(key)
decrypted_data = aes.decrypt(crypto_data)
```

---

## ✨ Melhorias Implementadas

Este projeto vai além do básico com as seguintes melhorias:

### 1. **Interface Amigável**
- Mensagens coloridas e formatadas
- Emojis para melhor visualização
- Feedback claro sobre cada operação

### 2. **Tratamento de Erros Robusto**
- Try-except em todas as operações críticas
- Mensagens de erro descritivas
- Validação de existência de arquivos

### 3. **Documentação Completa**
- Docstrings em todas as funções
- Comentários explicativos
- Type hints para melhor legibilidade

### 4. **Boas Práticas**
- Código modular e reutilizável
- Funções com responsabilidade única
- Seguindo PEP 8 (estilo Python)

### 5. **Segurança**
- Avisos legais claros
- Mensagens educacionais
- Uso apenas em arquivos de teste

---

## 🚀 Possíveis Expansões

Ideias para expandir este projeto:

### Nível Intermediário
- [ ] Criptografar múltiplos arquivos em um diretório
- [ ] Adicionar interface gráfica (GUI) com Tkinter
- [ ] Gerar chaves aleatórias para cada execução
- [ ] Salvar log de operações realizadas
- [ ] Adicionar barra de progresso para arquivos grandes

### Nível Avançado
- [ ] Implementar criptografia assimétrica (RSA + AES)
- [ ] Adicionar compressão antes da criptografia
- [ ] Criar servidor C2 (Command and Control) educacional
- [ ] Implementar detecção e prevenção de ransomware
- [ ] Adicionar sandbox para testes seguros

### Nível Expert
- [ ] Implementar evasão de detecção (educacional)
- [ ] Adicionar ofuscação de código
- [ ] Criar sistema de recuperação com backup
- [ ] Implementar criptografia em memória
- [ ] Desenvolver dashboard de análise forense

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

### Diretrizes de Contribuição

- Mantenha o foco educacional do projeto
- Documente todas as mudanças
- Siga as boas práticas de Python (PEP 8)
- Adicione testes quando possível
- Atualize o README se necessário

---


---

## 📝 Licença

Este projeto está sob a licença **Educacional**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

```
MIT License - Uso Educacional

Copyright (c) 2026 [AMANDA]

Este software é fornecido apenas para fins educacionais.
O uso malicioso é estritamente proibido e pode resultar em 
consequências legais.
```

---

## 🙏 Agradecimentos

- **Digital Innovation One (DIO)** - Pela oportunidade de aprendizado
- **Comunidade Python** - Pelas excelentes bibliotecas
- **Instrutores DIO** - Pelo conhecimento compartilhado

---

## 📚 Referências

- [Python Official Documentation](https://docs.python.org/3/)
- [pyaes Documentation](https://github.com/ricmoo/pyaes)
- [AES Encryption Standard](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
- [NIST Cryptographic Standards](https://csrc.nist.gov/)

---




---

<div align="center">

**⭐ Se este projeto foi útil, deixe uma estrela!**

Made with ❤️ for educational purposes

[⬆ Voltar ao topo](#-ransomware-educacional-em-python)

</div>
