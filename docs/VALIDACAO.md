# Validar o JAR sem mexer na base de trabalho

Na raiz do projeto, com JDK 21 e Maven:

```bash
mvn --batch-mode --no-transfer-progress clean verify
bash examples/demo.sh
```

O script usa dados fictícios, roda processos Java reais e verifica valores esperados de lucro, ganho por hora e saldo de caixa. Ele recusa caminhos de banco já existentes. Você pode passar um caminho novo como primeiro argumento; sem argumento, o caminho temporário é exibido ao final e o banco fica disponível para inspeção.

Na aba **Actions → Java CI**, abra o run do commit e baixe `calculadora-entregador-java21` ou `resultados-junit`. Esses artefatos de CI não são uma release do GitHub.
