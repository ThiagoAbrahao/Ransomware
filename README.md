# Simulador de Ransomware (Estudo em Cibersegurança)

Projeto educacional em Python que simula o funcionamento básico de um *ransomware* utilizando criptografia simétrica (`Fernet`) em um diretório controlado (`test_files`). O objetivo é compreender na prática a varredura de arquivos, a geração/uso de chaves criptográficas e o impacto operacional desse tipo de ameaça, servindo como base para estudos de defesa e resposta a incidentes.

> **Aviso Legal / Uso Ético:** Este código tem finalidade estritamente acadêmica e de aprendizado em cibersegurança. Execute apenas em ambiente isolado (máquina virtual ou pasta descartável) e nunca em sistemas, arquivos pessoais ou redes sem autorização expressa.

## Como o Script Funciona

O fluxo principal (`main()`) executa seis etapas:

1. **Geração da chave (`gerar_chave`)**: cria uma chave simétrica via `Fernet.generate_key()` e a salva localmente em `chave.key`.
2. **Carregamento da chave (`carregar_chave`)**: lê os bytes salvos em `chave.key`.
3. **Descoberta de arquivos (`encontrar_arquivos`)**: percorre recursivamente o diretório `test_files` com `os.walk`, ignorando o próprio script (`ransoware.py`) e arquivos de chave (`.key`).
4. **Criptografia (`criptografar_arquivo`)**: lê o conteúdo binário de cada arquivo encontrado, aplica `Fernet(chave).encrypt()` e sobrescreve o arquivo original.
5. **Nota simulada (`criar_mensagem_resgate`)**: gera o arquivo `LEIA ISSO.txt` no diretório de execução com uma mensagem fictícia de resgate.
6. **Saída no terminal**: exibe a confirmação de execução.

## Pré-requisitos

- **Python 3**
- Biblioteca **`cryptography`**

###bash
pip install cryptography

#Execução Segura em Laboratório
   Clone o repositório em um ambiente isolado:

git clone [https://github.com/ThiagoAbrahao/Ransomware.git](https://github.com/ThiagoAbrahao/Ransomware.git)
cd Ransomware

#Crie a pasta de testes (test_files) com arquivos fictícios (nunca use dados reais):

mkdir test_files
   echo "arquivo de teste" > test_files/exemplo.txt

mkdir test_files
echo "arquivo de teste" > test_files/exemplo.txt

#Execute o script (verifique o nome exato do arquivo .py no repositório, ex.: ransoware.py):

python ransoware.py

-Após o teste, você pode inspecionar a geração de chave.key, LEIA ISSO.txt e o conteúdo cifrado dentro de test_files.

##Observações Técnicas e Lições de Defesa
-Escopo local e chave em texto claro: por ser um modelo didático, a chave é salva localmente em chave.key (sem exfiltração nem criptografia assimétrica), e o alvo está fixo em "test_files".

-Reversibilidade: como o algoritmo é simétrico (Fernet), manter chave.key intacta permite reverter os dados usando o método decrypt() em um script de descriptografia correspondente.

-Mitigação no mundo real: backups 3-2-1/imutáveis, princípio do menor privilégio, monitoramento de leitura/escrita em massa e políticas de EDR reduzem drasticamente o impacto desse tipo de ataque.
