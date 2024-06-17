# Welcome to the GH4W-la4-mod4 wiki!
## Atividade Módulo 4
### Laboratório – Módulo 4: Modern Development

Finalizamos as aulas do Módulo 4 é hora de colocar em prática!

Obs: Realizar a atividade é crucial para consolidar os conhecimentos adquiridos durante a aula. Além disso, a conclusão das atividades é um pré-requisito essencial para participar da avaliação e concorrer à premiação do voucher GitHub Foundations.

Objetivo: Esta atividade tem como objetivo ajudar vocês a entenderem e praticarem os conceitos básicos do GitHub Codespaces e do GitHub Actions, uma poderosa ferramenta de automação oferecida pelo GitHub para construir, testar e implantar seu código.

Criar um Repositório no GitHub:
 Crie um repositório no GitHub (assim como vocês fizerem nas atividades anteriores, e caso tenham dúvidas no video tem o passo a passo)
Nomeie o repositório como "github-actions-dotnet-webapp"
Selecione a opção para inicializar o repositório com um arquivo README.md.


Selecione a opção para inicializar o repositório com um arquivo .gitignore e selecione o template do VisualStudio.

Criar o Código da Aplicação:
Inicialize um Codespace.
Clique no botão “Code”.

Selecione a aba "Codespaces"


Clique no botão “Create codespace on main”. 

Aguarde até que o setup esteja completo.

Crie uma aplicação dotnet core wepapp usando a lista de comandos abaixo: (executar os comandos no terminal. Veja no video passo a passo)
Criar o webapp: dotnet new webapp -n github4women
Baixar as dependências: dotnet restore **/*.csproj
Compilar o webapp: dotnet build **/*.csproj --no-restore

Rodar o wepapp: dotnet run --project **/*.csproj

Observação: O Codespace dá a opção de abrir o browser com o webapp rodando. Para isso clique no botão “Open in Browser”. Para parar a execução do webapp precione as teclas “ctrl+c”.

A screenshot of a computer 
Description automatically generated

Criar o arquivo de Workflow:
Crie um arquivo YAML para definir o workflow. Nomeie-o como dotnet-build.yml e salve-o na pasta “.github/workflows” do seu repositório.

Observação: Você pode continuar usando o codespace para realizar esse passo.

Configurar o Workflow:
O arquivo YAML do workflow deve ser configurado para executar duas ocasiões:
Uma ação acionada por evento de push para o repositório.
Outra ação agendada para ser executada a cada hora.
Utilize pelo menos uma action pré-existente do GitHub e pelo menos um script personalizado

Executar o Workflow:
Faça um push das alterações para o repositório no GitHub.


Verifique se o workflow é acionado corretamente.

Baixar o Log do Workflow:
Após a execução do workflow, baixe o log gerado.


Adicione o arquivo de log e o arquivo YAML do workflow na pasta de entregas do portal de atividade.

Entrega da Atividade:
Ao finalizar, utilize o template disponível abaixo. Clique no botão abaixo "Download" (lado direito) e  faça download do arquivo, preencha com as informações da atividade realizada, como print de telas, link do repositório e do YAML do workflow . Após isso, faça o upload do arquivo clicando em "Selecionar arquivos para upload" (centralizado na tela embaixo de "Envie sua tarefa").

OBS: Não é necessário enviar .zip dos logs, somente o .docx com os prints e link do repositório e do arquivo YAML.

Parabéns! Você concluiu o laboratório com sucesso! 
