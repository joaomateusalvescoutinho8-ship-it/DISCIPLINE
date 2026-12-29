DISCIPLINE v2.9 — correção de ilustração e abertura de exercícios

- A ilustração enviada pelo usuário foi associada ao exercício Supino inclinado máquina, sem redesenho da arte.
- O salvamento agora trata falhas de localStorage em visualizadores Android content:// sem interromper a abertura do exercício.
- Os cartões usam um único caminho de clique delegado para evitar acionamento duplicado.

Observação: alguns visualizadores content:// bloqueiam armazenamento persistente. Nesses casos, a sessão funciona durante a página aberta, mas pode não sobreviver ao fechamento do navegador. Para persistência confiável, abrir o arquivo em navegador/origem que permita armazenamento local.


DISCIPLINE v3.0: ilustrações específicas para cadeira abdutora, panturrilha máquina, cadeira flexora sentada e abdominal; cartões usam acionamento direto por toque (onclick) para maior compatibilidade com visualizadores Android content://. A imagem do supino inclinado permanece compartilhada entre Upper Body A e Upper Body B.


Versao 3.2: correcao do toque nos cartoes de exercicio e botao de inicio; ilustracao redesenhada da cadeira flexora sentada (flexao do joelho), com rolo nos tornozelos e apoio nas coxas.

DISCIPLINE v3.4 — correção definitiva da abertura individual dos exercícios
- Corrigida a recursão infinita na camada de renderização da sessão: a função base agora tem nome próprio (renderSessionBase) e o wrapper renderSession chama essa base, em vez de capturar a própria declaração duplicada.
- Mantidos o fluxo de toque individual, a navegação de volta à lista, os registros por série e o status de exercícios pulados.
- Teste automatizado em navegador Chromium: abertura dos 20 exercícios dos três treinos, incluindo ordem inversa; retorno à lista; registro de 3 séries e conclusão; exercício pulado permanece não concluído. Nenhum erro JavaScript de execução foi observado nesses testes.
