# Ransomware (Estudo em Cibersegurança)

Projeto acadêmico e de laboratório voltado à compreensão do ciclo de operação de ameaças de criptografia de arquivos — varredura, cifragem, notificação e impacto operacional — com foco em análise comportamental, prevenção e resposta a incidentes.

> **Aviso Legal / Uso Ético:** Este repositório tem finalidade estritamente educacional e de pesquisa defensiva (estudo de detecção, forense e resiliência). Não execute este código fora de um ambiente isolado nem em sistemas, arquivos ou redes sem autorização expressa.

## Objetivos do Projeto

- Estudar o comportamento típico de rotinas de cifragem em diretórios de teste.
- Apoiar a criação de hipóteses de detecção (telemetria de I/O, renomeação em massa e processos suspeitos).
- Documentar práticas de contenção, backup imutável e recuperação pós-incidente.

## Estrutura do Repositório

Verifique os arquivos, scripts e eventuais exemplos diretamente na aba **Code** do GitHub para confirmar a organização atual antes de qualquer inspeção ou teste.

## Execução Segura em Laboratório

1. Utilize **exclusivamente** uma máquina virtual isolada (sem rede de produção, pastas sincronizadas na nuvem ou dados reais) e com *snapshot* prévio:
   ```bash
   git clone [https://github.com/ThiagoAbrahao/Ransomware.git](https://github.com/ThiagoAbrahao/Ransomware.git)
   cd Ransomware

Inspecione o código estaticamente antes de rodar qualquer rotina e garanta que apenas um diretório de teste descartável seja alvo.

Restaure o snapshot da VM ao final dos experimentos.

## Defesas, Detecção e Recuperação
-Backups 3-2-1 e imutabilidade: Mantenha cópias offline ou com bloqueio de exclusão/alteração para garantir recuperação sem pagamento de resgate.

-Controle de acesso e EDR: Aplique princípio do menor privilégio, Controlled Folder Access / bloqueio de alterações em massa e regras de ransomware canary files.

-Isolamento de rede e resposta: Segmente compartilhamentos SMB/rede e tenha playbooks de contenção testados.
