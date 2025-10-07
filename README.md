# am.kon.packages.dac.mysql

`am.kon.packages.dac.mysql` mirrors the Microsoft SQL Server DAC provider but targets MySQL using the `MySql.Data` ADO.NET driver. It implements the shared `IDataBase` contract from `am.kon.packages.dac.primitives`, giving you the same helper surface for executing SQL batches, handling transactions, and materialising tabular data.

## Installation

```bash
 dotnet add package am.kon.packages.dac.mysql
```

## Creating a database instance

```csharp
using am.kon.packages.dac.mysql;

var database = new DataBase(
    connectionString: "Server=localhost;Database=app;Uid=root;Pwd=change-me;",
    cancellationToken: stoppingToken);
```

The cancellation token is honoured by all async members so you can signal graceful shutdowns.

## Building parameter lists

```csharp
using MySql.Data.MySqlClient;

var parameters = new DacMySqlParameters()
    .AddItem("@CustomerId", 42)
    .AddItem(new MySqlParameter("@IsActive", true));
```

You can add ad-hoc name/value pairs, existing `MySqlParameter` instances, or even hydrate the collection from a POCO via `ReadFromObject`.

## Reading data

```csharp
await using var reader = await database.ExecuteReaderAsync(
    sql: "CALL reporting_get_customer(@CustomerId)",
    parameters: parameters.ToArray(),
    commandType: CommandType.StoredProcedure);

while (await reader.ReadAsync())
{
    Console.WriteLine(reader.GetString("display_name"));
}
```

## Executing non-query and scalar commands

```csharp
int affected = await database.ExecuteNonQueryAsync(
    sql: "UPDATE customers SET is_active = 0 WHERE customer_id = @CustomerId",
    parameters: parameters.ToArray());

object lastId = await database.ExecuteScalarAsync(
    sql: "SELECT LAST_INSERT_ID()",
    parameters: Array.Empty<MySqlParameter>());
```

## Filling existing containers

```csharp
var table = new DataTable();
database.FillData(
    dataOut: table,
    sql: "SELECT * FROM orders WHERE customer_id = @CustomerId",
    parameters: parameters.ToArray());
```

Use `FillDataTable`, `FillDataSet`, `GetDataTable`, and `GetDataSet` when you prefer strongly typed helpers.

## Batching work with a shared connection

```csharp
var totals = await database.ExecuteSQLBatchAsync(async connection =>
{
    var conn = (MySqlConnection)connection;

    using var countCustomers = new MySqlCommand("SELECT COUNT(*) FROM customers", conn);
    int customerCount = Convert.ToInt32(await countCustomers.ExecuteScalarAsync(stoppingToken));

    using var countOrders = new MySqlCommand("SELECT COUNT(*) FROM orders", conn);
    int orderCount = Convert.ToInt32(await countOrders.ExecuteScalarAsync(stoppingToken));

    return (customerCount, orderCount);
});
```

Set `closeConnection: false` if you plan to keep the connection alive beyond the delegate.

## Transactional batches

```csharp
await database.ExecuteTransactionalSQLBatchAsync(async transaction =>
{
    var conn = (MySqlConnection)transaction.Connection;
    var tx = (MySqlTransaction)transaction;

    using var debit = new MySqlCommand("UPDATE accounts SET balance = balance - @amount WHERE id = @source", conn, tx);
    debit.Parameters.AddWithValue("@amount", amount);
    debit.Parameters.AddWithValue("@source", sourceId);
    await debit.ExecuteNonQueryAsync(stoppingToken);

    using var credit = new MySqlCommand("UPDATE accounts SET balance = balance + @amount WHERE id = @target", conn, tx);
    credit.Parameters.AddWithValue("@amount", amount);
    credit.Parameters.AddWithValue("@target", targetId);
    await credit.ExecuteNonQueryAsync(stoppingToken);

    return true;
});
```

Throwing a `DacSqlExecutionReturnedErrorCodeException`, `DacSqlExecutionException`, or any other exception causes the transaction to roll back automatically. Use the `throwDbException`, `throwGenericException`, and `throwSystemException` flags to adjust error propagation.

## Handling stored procedure return codes

Each execution helper wires a `@return_value` parameter with `ParameterDirection.ReturnValue`. If a stored procedure (or generated SQL) assigns a non-zero value, the code throws `DacSqlExecutionReturnedErrorCodeException` and exposes the `RetCode` plus the return payload.

## Extending the provider

Derive your own class to bundle domain-specific helpers:

```csharp
public sealed class ReportingDatabase : DataBase
{
    public ReportingDatabase(string connectionString, CancellationToken token)
        : base(connectionString, token) { }

    public Task<DataTable> LoadMonthlySummaryAsync(int year, int month)
    {
        var parameters = new DacMySqlParameters()
            .AddItem("@p_year", year)
            .AddItem("@p_month", month);

        return Task.FromResult(GetDataTable(
            sql: "CALL reporting_monthly_summary(@p_year, @p_month)",
            parameters: parameters.ToArray(),
            commandType: CommandType.StoredProcedure));
    }
}
```

Use this derived database from your repositories or register it with the MySQL service wrapper described below.
