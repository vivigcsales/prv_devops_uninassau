
## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
R- git init inicializa o repositório, enquanto git clone como o nome diz, clona fazendo uma cópia dele localmente

2. O que faz o comando `git status`?
R- verifica o status do fluxo e lista qual branch vc está atualmente

3. Para que serve o `git add` antes do `git commit`?
R- para staging das mudanças antes de serem enviadas definitivamente por commit

4. Qual a diferença entre `git pull` e `git fetch`?
R- o pull ele é tipo um "tudo em um" que puxa todas as novidades e sincroniza (baixa e mescla), ele é mais rápido.
o fetch apenas baixa os dados, atualizando as ramificações mas não mexe no diretório ou nos arquivos.

5. O que é um branch e por que ele é usado?
R- branch é uma ramificação do projeto. permite que seja criada uma linha do tempo separada da "prinipal" (main) e possui várias funcionalidades. é utilizada principalmente pela organização, porque é possível fazer uma branch pra cada tarefa por ex. também para fazer as alterações de código serem mais seguras, porque se algo der errado o código principal continua intacto. além de permitir que equipes de várias pessoas trabalhem juntas 

6. O que é um Pull Request no GitHub?
R- pull request é quando enviamos um pedido pra que as alterações sejam incorporadas

7. Explique a diferença entre branch de origem e branch de destino em um PR.
R- a branch de origem é de onde vieram as alterações e a de destino é para onde essas alterações feitas serão enviadas.

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
R- conflito de merge, o git interrompe o processo e pede ao humano pra decidir manualmente qual vai ser mantida

9. Para que serve o arquivo `.gitignore`?
R- para listar quais arquivos e pastas o git deve ignorar completamente 

10. Qual é a função do `README.md` em um projeto?
R- funciona como um manual do projeto ou a "vitrine". é o primeiro arquivo geralmente que alguém lê pra entender. ele explica o que o projeto faz, como instalar/acessar/usar e quais tecnologias foram utilizadas