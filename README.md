# Tasking institucional

O site https://taskingai.com.br/ acompanha o último deploy bem-sucedido da master em thiagoluizaraujo/tskg.beta. Sem QA. A cada cinco minutos o Actions verifica a versão. O agendamento pode sofrer atrasos e o GitHub pode suspender agendamentos por inatividade em repositórios públicos. Use Actions > Publicar Tasking institucional > Run workflow na main para executar imediatamente.

A publicação usa os arquivos estáticos da revisão exata do beta. Só depois do sucesso o próprio Actions registra o conteúdo em public/ e a revisão em BETA_COMMIT. Se a publicação falhar, a rotina tenta de novo. Não há token permanente de escrita entre repositórios.

Altere o site em tskg.beta. Para voltar a uma versão anterior, reverta a mudança no beta e publique novamente. Mantenha a lista de arquivos nos dois workflows sincronizada quando criar novos arquivos na raiz.
