### Atributos de Qualidade (Requisitos Não Funcionais)

Requisitos de Atributos de Qualidade: qualificação dos requisitos
funcionais ou da aplicação como um todo. Por exemplo, para o atributo
desempenho, descrevendo o tempo máximo de resposta do sistema após a
confirmação do registro da devolução do item.

|Tipo: Desempenho  | Cenário: Lançar um empréstimo não deve demorar mais de 3s |
| ------------- |:-------------|
| Fonte| O usuário|
| Estimulo| Quando: lançar um empréstimo.|
| Artefato| A rotina que cadastra um empréstimo.|
| Ambiente| Em execução.|
| Resposta| Deve retornar o resultado, nem que seja parcial, em menos de 3s.|
| Medido por| A requisição e renderização das informações deve ser executada em menos de 3 segundos|

|Tipo: Testabilidade| Cenário: Cobertura de teste total |
| ------------- |:-------------|
| Fonte| O desenvolvedor|
| Estimulo| Quando: empacotar o sistema.|
| Artefato| O código fonte.|
| Ambiente| Em desenvolvimento.|
| Resposta| Deve o script de build deve informar a cobertura de testes.|
| Medido por| A cobertura não deve ser inferior a 100%.|
