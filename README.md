# Simulador de Ransomware (Estudo em Cibersegurança)

Projeto educacional em Python que simula o funcionamento básico de um ransomware usando criptografia simétrica (Fernet) da biblioteca cryptography sobre um diretório controlado (test_files). O objetivo é estudar na prática a varredura recursiva de arquivos, a geração e o uso de chaves simétricas, o impacto de sobrescrita de conteúdo e as medidas de defesa e resposta a incidentes.

Aviso legal e uso ético: este código tem finalidade estritamente acadêmica e defensiva. Execute apenas em ambiente isolado (máquina virtual com snapshot ou pasta descartável) e nunca em sistemas, arquivos pessoais ou redes sem autorização expressa.

## Arquitetura e Fluxo de Execução

O script é organizado em seis funções principais acionadas por main():

1. gerar_chave(): gera uma chave simétrica com Fernet.generate_key() e grava os bytes em chave.key no diretório de execução.
2. carregar_chave(): lê e retorna o conteúdo binário armazenado em chave.key.
3. criptografar_arquivo(arquivo, chave): instancia Fernet(chave), lê o arquivo alvo em modo binário ("rb"), aplica f.encrypt(dados) e sobrescreve o mesmo arquivo ("wb") com o conteúdo cifrado.
4. encontrar_arquivos(diretorio): percorre recursivamente o diretório informado com os.walk, montando caminhos completos e ignorando arquivos cujo nome seja "ransoware.py" ou que terminem com ".key".
5. criar_mensagem_resgate(): cria o arquivo LEIA ISSO.txt no diretório de execução com uma mensagem fictícia de cobrança de resgate.
6. main(): executa a sequência completa tendo "test_files" como diretório alvo e imprime a confirmação no terminal.

## Dependências

- Python 3
- cryptography (módulo cryptography.fernet)

## Limitações e Comportamentos Observados no Código

- Alvo fixo e sem descriptografia embutida: o script atua apenas sobre "test_files" e não inclui rotina de reversão (decrypt()).
- Chave local sem exfiltração: por ser um modelo didático, chave.key permanece no disco local, sem envio por rede nem encapsulamento assimétrico.
- Sobrescrita de chave em reexecuções: chamar gerar_chave() novamente substitui chave.key e pode cifrar novamente arquivos já alterados, inviabilizando a recuperação com a chave anterior.
- Detalhes de implementação presentes no código: o filtro de exclusão compara com o literal "ransoware.py" (grafia do próprio script), e criar_mensagem_resgate() concatena linhas sem quebra de linha explícita na primeira chamada.

## Defesa, Detecção e Recuperação

- Backups 3-2-1 e imutabilidade: manter cópias fora do domínio principal e protegidas contra exclusão ou alteração reduz a necessidade de pagamento.
- Controle de acesso e superfície: aplicar princípio do menor privilégio, restringir permissões de escrita e isolar ambientes de teste.
- Telemetria e resposta: monitorar picos de leitura/escrita, renomeações em massa, criação de notas de texto inesperadas e execução de scripts a partir de diretórios temporários.

Autor: Thiago Abrahao (https://github.com/ThiagoAbrahao)
