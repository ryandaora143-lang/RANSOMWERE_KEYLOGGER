# Simulação de Malware (Ransomware e Keylogger) — Projeto Educacional

Projeto desenvolvido como parte do bootcamp **Cibersegurança do Zero à Prática** (DIO/Santander), com o objetivo de compreender, na prática, o funcionamento de ameaças digitais comuns e refletir sobre como detectá-las, mitigá-las e se proteger delas.

⚠️ **Aviso:** todo o código foi executado **exclusivamente em ambiente controlado e isolado**, com fins educacionais. Nenhum dos scripts foi utilizado fora desse contexto.

## Créditos

O código-base do Ransomware Simulado e do Keylogger Simulado utilizado neste projeto foi fornecido como material didático do curso CIBERSEGURANÇA Santander da DIO. A autoria original do código pertence ao curso; este repositório documenta sua execução, funcionamento observado e reflexão pessoal sobre defesas, como parte do processo de aprendizado.

## Objetivo do projeto

- Compreender o funcionamento prático de ransomware e keylogger.
- Identificar como esses malwares exploram vulnerabilidades e brechas humanas.
- Refletir sobre estratégias de defesa e prevenção.
- Documentar o processo de aprendizado.

## Ambiente

 utilizei o vscode para execução dos códigos, e um email de teste para o envio das informações do keylogger.

## O que foi feito

### Ransomware Simulado

 o script localizou arquivos de teste, criptografou o conteúdo e gerou uma mensagem de resgate simulada para o alvo.

### Keylogger Simulado

o código captura as teclas digitado pelo usuário e envia um email diretamente para o atacante com as informações coletadas.

## Reflexão sobre Defesa

importante sempre termos em mente não clicar em qualquer link que vemos, sempre ter um SO e aplicativos atualizados, e um bom antivírus.

### Ransomware

**Vetor de entrada mais comum:** phishing — e-mails ou anexos maliciosos que induzem a vítima a executar o malware.

**Defesas mais relevantes:**
- **Antivírus:** detecta a assinatura do arquivo malicioso antes da execução, ou identifica comportamento suspeito em tempo real (ex.: muitos arquivos sendo criptografados em sequência rápida).
- **Conscientização do usuário:** reconhecer sinais de phishing, como:
  - Erros de ortografia e gramática no e-mail (ainda comuns, mesmo com phishing cada vez mais sofisticado).
  - Remetente suspeito ou inconsistente.
  - Linguagem de urgência ou medo ("sua conta será bloqueada", "ação necessária imediatamente").

### Keylogger

**Vetor de entrada mais comum:** instalação oculta dentro de outro programa (cavalo de troia), geralmente de fontes não confiáveis.

**Defesas mais relevantes:**
- **Conscientização do usuário:** baixar programas apenas de fontes confiáveis e oficiais.
- **Antivírus sempre ativo:** segunda camada de verificação.
- **Firewall:** não impede a instalação (que já ocorre de forma oculta), mas pode monitorar e bloquear **conexões de saída não autorizadas** — no caso do keylogger, a tentativa de enviar os dados capturados por e-mail, barrando o vazamento antes que se concretize.

### Conclusão

Os dois cenários reforçam que **nenhuma defesa isolada é suficiente**. Antivírus, firewall e conscientização do usuário atuam em momentos diferentes da cadeia de ataque — prevenção da instalação, contenção pós-infecção e redução do fator humano. A combinação dessas camadas (defesa em profundidade) é o que realmente reduz o risco.

## Estrutura do repositório

```
RANSOMWARE_KEYLOGGER/
├── README.md
├── reflexao-defesa.txt
├── RANSOMWARE/
│   └── (scripts do projeto)
├── KEYLOGGER/
│   └── (scripts do projeto)
├── IMAGENS_RANSOMWARE/
│   └── (capturas de tela)
└── IMAGENS_KEYLOGGER/
    └── 
```

## Aprendizados

ficou muito mais claro como a consientizaçao de boas pratica em cibersegurança e importante, esse projeto e pequeno e já da para fazer um estrago grande, se evoluir e aprimorar ele, da pra ter resultados muito maiores.
