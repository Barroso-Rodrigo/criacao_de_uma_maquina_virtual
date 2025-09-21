# Como criar uma máquina virtual pelo Azure

Obs.:
- Para o desenvolvimento de uma VM é necessário entender que à o SLA e como cada tipo terá seu funcionamento, sendo eles de 99%, 99,9%, 99,95%, 99,99% e 99,999%. Cada um contendo seu preço para funcionamento e seu tempo que pode ficar inativo, constando no contrato.
  
Passo a passo.:

 - Para a criação dessa VM é necessário estar no site da azure(https://portal.azure.com/) e seguir para a aba de criar um recurso e depois criar uma máquina virtual, já nessa área será precsio dar nome a sua VM e indicar em qual região você vai querer que ela atue, jubtamento com a opção de dsiponibilidade que irá atuar, entre "Nenhuma redundância infraestrutura necessária", "Zona de disponibilidade", "Conjunto de dimensionamento de máquinas virtuais" ou "Conjunto de disponibilidade", cada uma contendo sua especificação e que pode atender da melhor forma sua demanda, separando fisicamente sseus recursos, distribuindo suas VMs automaticamente ou não entre domínios de falha.
 - Após escolher da melhor forma sua opção, terá a escolha de em quantas VMs por zona seria criada.
  - Ao final clique em "Revisar+criar", após a revisão e validação clique em "Criar"
  
