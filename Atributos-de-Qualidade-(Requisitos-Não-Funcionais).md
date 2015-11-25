### Atributos de Qualidade (Requisitos Não Funcionais)

Requisitos de Atributos de Qualidade: qualificação dos requisitos
funcionais ou da aplicação como um todo. Por exemplo, para o atributo
desempenho, descrevendo o tempo máximo de resposta do sistema após a
confirmação do registro da devolução do item.

|Tipo: Manutenibilidade| Cenário: Mudanças no código em tempo viável|
| ------------- |:-------------|
| Fonte| O desenvolvedor|
| Estimulo| Quando: modificações em diferentes partes do sistema provindas de solicitações de usuários.|
| Artefato| Várias classes.|
| Ambiente| Em desenvolvimento.|
| Resposta| O desenvolvedor consegue realizar as modificações em tempo viável.|
| Medido por| As modificações realizadas nas classes não determinam a recompilação de todo o sistema para implantação.|

|Tipo: Desempenho  | Cenário: Lançar um empréstimo não deve demorar mais de 3s |
| ------------- |:-------------|
| Fonte| O usuário|
| Estimulo| Quando: lançar um empréstimo.|
| Artefato| A rotina que cadastra um empréstimo.|
| Ambiente| Em execução.|
| Resposta| Deve retornar o resultado, nem que seja parcial, em menos de 3s.|
| Medido por| A requisição e renderização das informações deve ser executada em menos de 3 segundos|

|Tipo: Disponibilidade| Cenário: Acesso via web(http) |
| ------------- |:-------------|
| Fonte| O usuário|
| Estimulo| Quando: executar consultas e empréstimos.|
| Artefato| O sistema.|
| Ambiente| Em execução.|
| Resposta| Deve estar disponível para acesso via web browser.|
| Medido por| Disponibilidade do serviço com proporção mínima de 99% de falhas, quando online.|

|Tipo: Testabilidade| Cenário: Cobertura de teste |
| ------------- |:-------------|
| Fonte| O desenvolvedor|
| Estimulo| Quando: empacotar o sistema.|
| Artefato| O código fonte.|
| Ambiente| Em desenvolvimento.|
| Resposta| Deve o script de build deve informar a cobertura de testes.|
| Medido por| A cobertura deve ser informada.|
