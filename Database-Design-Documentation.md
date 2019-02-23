![](https://github.com/DanielHenry/tax-calculator-server/blob/develop/doc/database.png)

## List of Tables (Use MySQL)
### taxes
#### Properties
| Column Name | Data Type | Not Null  | Auto Increment | Key | Default       | Extra | Comment |
| ----------- | --------- | --------- | -------------- | --- | ------------- | ----- | ------- |
| id          | UUID      | :heavy_check_mark: | :x: | PRIMARY KEY |         |   | id for taxes table      |
| name        | VARCHAR(255) | :heavy_check_mark: | :x: |          |         |   | Tax's name              |
| tax_code    | INT(1) | :heavy_check_mark: | :x:    |             | 1       |   | Tax's code (1, 2, or 3) |
| price       | INT(11) | :heavy_check_mark: | :x:   |             | 0       |   | price                   |
| created_at  | TIMESTAMP | :heavy_check_mark: | :x: |   | CURRENT_TIMESTAMP |   | timestamp when row created at |
| updated_at  | TIMESTAMP | :heavy_check_mark: | :x: |   | CURRENT_TIMESTAMP |   | timestamp when row updated at |
#### Data Example
| id                                   | name   | tax_code | price | created_at         | updated_at |
| a500e593-3122-4729-a066-95944fc79269 | Lucky Stretch | 2 | 1000 | 2019-02-23 09:53:22 | 2019-02-23 09:53:22 |
| 2470ffef-5cd6-4138-8ae8-57093ea16bc2 | Big Mac       | 1 | 1000 | 2019-02-23 09:54:17 | 2019-02-23 09:54:17 |
| e2883488-f035-4f86-a1db-33f48a760009 | Movie         | 3 | 150  | 2019-02-23 09:57:55 | 2019-02-23 09:57:55 |
