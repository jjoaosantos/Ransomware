# Executando o Script e Criptografando os Arquivos

## Cenário

Foi utilizado como base para o projeto as aulas e atividades propostas pela DIO. Em um ambiente simulado, foi implementado um script de ransoware com Python para compreender o funcionamento básico de ataques que utilizam criptografia para restringir o acesso a arquivos e analisar seus impactos sobre a disponibilidade e a integridade dos dados.

## Atividades Desenvolvidas

- **Criação do script de criptografia**: Foi utilizado a biblioteca do Fernat e Cryptography para criptografar os dados.
- **Simular um ataque para exigir o resgate dos dados**: Após os dados terem sido criptografados, é gerado um arquivo com as instruções para o resgate dos dados.
- **Geração de uma chave de descriptografia**: criação de um script de descriptografia, utilizado a biblioteca do Fernat e Cryptography para recuperar os dados.

## Medidas de Segurança

Todos os experimentos serão executados em um diretório isolado, utilizando exclusivamente arquivos fictícios. A chave de recuperação será armazenada de forma segura e independente dos arquivos de teste. 

A mensagem de resgate terá caráter demonstrativo, sem solicitação de pagamento ou qualquer interação financeira.

## Análise Prática

### 1. Preparação dos Arquivos

Inicialmente, foram criados arquivos fictícios dentro do diretório test_files, contendo informações utilizadas exclusivamente para a simulação. Os arquivos foram organizados da seguinte maneira:

<img width="947" height="251" alt="dados-descriptografados" src="https://github.com/user-attachments/assets/ac59d916-41f1-4f45-a316-3aa686323f43" />

dados_confidenciais: arquivo contendo informações de identificação e dados fictícios.

senhas.txt: arquivo contendo exemplos de credenciais e informações financeiras fictícias.

Essa etapa representa o cenário em que documentos e informações armazenados em um computador podem se tornar alvos de um ataque de ransomware.

### 2. Processo de Criptografia

Após a preparação dos arquivos, foi executado um script desenvolvido em Python para realizar a criptografia dos documentos presentes no diretório de testes.

Como resultado, o conteúdo original dos arquivos foi substituído por informações criptografadas, tornando os dados ilegíveis sem a utilização da chave correspondente.

<img width="975" height="244" alt="dados-criptografados" src="https://github.com/user-attachments/assets/83f50a13-cefd-41d6-ad0d-d9b09c3f919c" />

**Resultado observado**:

- Os arquivos originais deixaram de apresentar seu conteúdo em texto legível.
- Os dados passaram a ser representados por sequências de caracteres aleatórias.
- O acesso às informações originais ficou condicionado ao processo de descriptografia.

Essa etapa demonstra como um ransomware pode comprometer a disponibilidade dos dados de uma vítima.

### 3. Geração e Armazenamento da Chave

<img width="596" height="169" alt="chave-descriptografia" src="https://github.com/user-attachments/assets/707e7e24-c4c7-4b07-8c31-23bc109aeaba" />

Durante o experimento, foi gerado um arquivo denominado chave.key, responsável por armazenar a chave utilizada no processo de recuperação dos arquivos. A chave permite realizar a operação inversa à criptografia, restaurando o conteúdo original dos documentos.

Esse procedimento demonstra o método de extorção do atacante que poderá negociar a chave de descriptgrafia.

### 4. Mensagem de Resgate Simulada

<img width="808" height="196" alt="mensagem-resgate" src="https://github.com/user-attachments/assets/b2bff67d-6047-4f59-9e51-7d539191f039" />

Após a criptografia, foi apresentada uma mensagem denominada LEIA ISSO.txt, simulando a comunicação normalmente utilizada por operadores de ransomware. A mensagem informa que os arquivos foram criptografados e apresenta uma solicitação fictícia de pagamento em Bitcoin, seguida do envio de um comprovante para disponibilização da chave de recuperação. 

A mensagem reproduz características de ataques reais, nos quais os criminosos utilizam a indisponibilidade dos dados como mecanismo de pressão sobre as vítimas.

### 6. Processo de Descriptografia

Na etapa final, foi utilizado o procedimento de descriptografia com a chave armazenada em chave.key.

Após a execução do processo, os arquivos voltaram a apresentar seus conteúdos originais, permitindo verificar que a recuperação das informações foi realizada corretamente. 

A comparação entre os arquivos antes e depois da criptografia permitiu observar o impacto da operação e validar o funcionamento da rotina de recuperação.

## Análise de Segurança

O experimento demonstra alguns dos principais riscos associados aos ataques de ransomware: 

- Indisponibilidade de dados: a criptografia impede o acesso aos arquivos originais.
- Impacto operacional: a perda de acesso a documentos pode interromper atividades pessoais e profissionais.
- Extorsão financeira: mensagens de resgate exploram a necessidade de recuperação das informações.
- Gerenciamento de chaves: a segurança e a disponibilidade da chave são fundamentais para a recuperação dos dados.

Com base no experimento, destacam-se as seguintes medidas de proteção:

- Realizar backups periódicos e manter cópias offline ou imutáveis.
- Manter sistemas operacionais e aplicações atualizados.
- Utilizar soluções de proteção contra malware e monitoramento de atividades suspeitas.
- Restringir permissões de acesso aos diretórios e arquivos.
- Implementar autenticação multifator.
- Orientar usuários sobre phishing e engenharia social.

## Conclusão

A simulação permitiu compreender na prática como um ransomware pode utilizar mecanismos de criptografia para impedir o acesso a arquivos e como mensagens de resgate são empregadas para pressionar as vítimas. O experimento também evidenciou a importância de estratégias preventivas, especialmente a realização de backups e o controle de acesso. Além do aprendizado em Python, a atividade contribuiu para o desenvolvimento de conhecimentos relacionados à análise de ameaças, segurança da informação e documentação de experimentos técnicos.

