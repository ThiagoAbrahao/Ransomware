# Simulador de Ransomware

> **Estudo em Cibersegurança & Análise Defensiva** · `Python 3` · `cryptography (Fernet)`

Projeto educacional em Python que simula o funcionamento básico de um *ransomware* utilizando criptografia simétrica (**Fernet**) sobre um diretório controlado (**`test_files`**). O foco é entender na prática a varredura de arquivos, a geração e o uso de chaves simétricas, o impacto de sobrescrita de conteúdo e as estratégias de detecção, contenção e recuperação.

> ⚠️ **Aviso Legal e Uso Ético:** Finalidade estritamente acadêmica e defensiva. Execute apenas em ambiente isolado (máquina virtual com *snapshot* ou pasta descartável) e nunca em sistemas, arquivos pessoais ou redes sem autorização expressa.

---

## Visão Geral do Fluxo

| Etapa | Função | Responsabilidade | Artefato / Saída |
| :--- | :--- | :--- | :--- |
| **1** | `gerar_chave()` | Gera chave simétrica com `Fernet.generate_key()` | `chave.key` |
| **2** | `carregar_chave()` | Lê os bytes da chave salva em disco | Chave em memória |
| **3** | `encontrar_arquivos(diretorio)` | Varre recursivamente via `os.walk` ignorando o script e `.key` | Lista de caminhos |
| **4** | `criptografar_arquivo(arquivo, chave)` | Lê em `rb`, cifra com `Fernet.encrypt()` e sobrescreve em `wb` | Arquivos cifrados |
| **5** | `criar_mensagem_resgate()` | Gera nota fictícia de cobrança no diretório de execução | `LEIA ISSO.txt` |
| **6** | `main()` | Orquestra o fluxo tendo `test_files` como alvo | Log no terminal |

---

## Stack & Dependências

* **Linguagem:** Python 3
* **Criptografia:** `cryptography` (`cryptography.fernet.Fernet`)
* **Sistema de arquivos:** `os` (`os.walk`, `os.path.join`)

---

## Comportamentos & Limitações Observadas

* **Escopo restrito e sem reversão embutida:** atua sobre `test_files` e não contém rotina correspondente de descriptografia (`decrypt()`).
* **Chave local sem exfiltração:** por ser um modelo didático, `chave.key` permanece no disco local, sem envio por rede nem encapsulamento assimétrico.
* **Risco de sobrescrita em reexecuções:** rodar `gerar_chave()` novamente substitui `chave.key` e pode cifrar arquivos já alterados, quebrando a recuperação com a chave anterior.
* **Detalhes do código atual:** o filtro compara com o literal `ransoware.py` (grafia do próprio script), e `criar_mensagem_resgate()` concatena linhas sem quebra explícita na primeira chamada.

---

## Defesa, Detecção & Resposta

* **Resiliência:** backups 3-2-1 com cópias offline ou imutáveis reduzem a dependência de recuperação no host afetado.
* **Controle de acesso:** princípio do menor privilégio, isolamento de diretórios e snapshots de laboratório limitam o raio de dano.
* **Telemetria:** alertas para picos de leitura/escrita, renomeações em massa, notas inesperadas e execução a partir de pastas temporárias.

---
