# Gerenciador de Finanças

Aplicação web em ASP.NET Core MVC para acompanhar finanças pessoais a partir do extrato bancário. Importa o CSV do Banco do Brasil, sugere categorias com base nas suas escolhas anteriores e mostra para onde o dinheiro vai.

> Projeto de estudo, feito para uso local por uma única pessoa. Não tem login nem testes automatizados.

## Funcionalidades

- **Importação em duas etapas:** o extrato é lido e revisado em uma prévia antes de ser gravado.
- **Sem duplicatas:** cada lançamento gera um hash SHA-256, então importar o mesmo extrato duas vezes não repete transações.
- **Categorização que aprende:** ao categorizar um estabelecimento, a escolha vira regra e é sugerida nos próximos extratos.
- **Transações manuais:** para dinheiro em espécie e ajustes. Só elas podem ser editadas ou excluídas; nas do extrato, muda-se apenas a categoria.
- **Filtros:** por mês, categoria, tipo e texto.
- **Dashboard:** evolução mensal, gastos por categoria, estabelecimentos com maior gasto e gastos por dia da semana.

## Tecnologias

.NET 10, ASP.NET Core MVC, Entity Framework Core, SQLite, CsvHelper, Bootstrap e Chart.js.

## Como rodar

Requer o [SDK do .NET 10](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/Grogww/GerenciadorDeFinancasASPNET.git
cd GerenciadorDeFinancasASPNET
mkdir -p data/db
dotnet tool restore
dotnet ef database update
dotnet run
```

No PowerShell, crie a pasta com `mkdir data/db`. Ela precisa existir antes da migration, porque o banco não é versionado.

Depois, abra no navegador o endereço mostrado no terminal.

## Formato do extrato

CSV separado por vírgula, em Latin-1, com as colunas nesta ordem:

```csv
"Data","Lançamento","Detalhes","N° documento","Valor","Tipo Lançamento"
"02/11/2026","Pix - Enviado","02/11 12:10 Padaria Exemplo","111","-25,50","Saída"
```

As linhas de saldo são ignoradas.

## Limitações

- Aceita apenas o formato de extrato do Banco do Brasil.
- Dois lançamentos idênticos no mesmo dia e sem número de documento são tratados como um só.
