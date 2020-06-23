Instalação
============

Instale o módulo.

Se você já utiliza o módulo de manutenção e possui equipamentos com campo
'Freqüência de Manutenção Preventiva' definida, um novo plano de manutenção será
automaticamente criado nesses equipamentos com o tipo de manutenção 'Instalar'.

Além disso, se existir uma solicitação do tipo 'preventiva', cujo estágio não está marcado como
'Solicitação concluída' e possui uma Data de solicitação correspondente à
'Próxima manutenção preventiva', a solicitação será atualizada com o
Tipo de manutenção 'Instalar'.

Verifique se você não possui várias solicitações 'preventivas' em um estágio que não seja
marcado como 'Solicitação realizada' e na mesma 'Data da solicitação' que o equipamento ou
a instalação do módulo falhará com um erro do usuário.

Uso
=====

Em vez de definir um período e uma duração para apenas uma manutenção preventiva
por equipamento, você pode definir vários tipos de manutenção preventiva para cada
equipamento.

Os tipos de manutenção devem ser definidos através do menu de configuração. O nome deles
deve ser único e pode ser definido como ativo ou inativo, caso não sejam
usado mais.

Em qualquer equipamento na guia de manutenção, o plano de manutenção deve estar acessível,
permitindo adicionar diferentes tipos de manutenção com seus
própria frequência e duração. A próxima data de manutenção será calculada
automaticamente de acordo com a data de início e a frequência definida, mas o
A solicitação de manutenção não será criada automaticamente, como é o caso do Odoo.
Módulo de manutenção. No plano, há também um campo que permite ao usuário definir o
horizonte de manutenção, insira as instruções a seguir na manutenção que
será encaminhado para a solicitação de manutenção gerada a partir do plano.

Este módulo usa o trabalho Cron original do módulo de Manutenção do Odoo para gerar
solicitações de manutenção. Para isso, leva em consideração o horizonte de planejamento e
gera todas as solicitações de manutenção cuja data de agendamento se enquadra nessa
horizonte de planejamento. Portanto, o gerente de manutenção pode ter um planejamento adequado
de quantas solicitações de manutenção estão programadas para o futuro. Sair do planejamento
horizonte a 0 criará apenas as solicitações de manutenção agendadas para
hoje.