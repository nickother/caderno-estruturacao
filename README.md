# Caderno de Estruturação

Página online do caderno de estruturação da empresa: 9 fases e a frente de marca.

**Endereço:** https://nickother.github.io/caderno-estruturacao/

## Onde ficam as respostas
Este repositório guarda **só a página**, sem nenhum dado. As respostas são gravadas no repositório **privado** `nickother/Emp.Automacoes`, no arquivo `dados/respostas.json`, com um commit por salvamento.

Quem abrir o endereço sem um token com acesso ao Emp.Automacoes vê só o caderno vazio.

## Como cada sócio conecta
- **Dono do repositório:** token *fine-grained* com acesso só ao Emp.Automacoes e permissão **Contents: Read and write**.
- **Sócio colaborador:** precisa ser colaborador do Emp.Automacoes e usar um token clássico com escopo `repo`.

O token fica guardado só no navegador de quem o colou.

## Atualizar a página
O código-fonte do caderno fica em `docs/index.html` no Emp.Automacoes. Depois de mudar o caderno lá, copie o arquivo para o `index.html` deste repositório.
