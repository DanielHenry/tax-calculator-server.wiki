![](https://github.com/DanielHenry/tax-calculator-server/blob/develop/doc/database.png)

## List of Tables (Use MySQL)
### 1. taxes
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
| <u>id</u>                            | name   | tax_code | price | created_at         | updated_at |
| ------------------------------------ | ------ | -------- | ----- | ------------------ | ---------- |
| 55403e14-d4c0-4ca8-9f0c-82e8a1e7fc3f | Lucky Stretch | 2 | 1000 | 2019-02-23 09:53:22 | 2019-02-23 09:53:22 |
| f754c6c0-d10a-4480-87e1-361735c86a05 | Big Mac       | 1 | 1000 | 2019-02-23 09:54:17 | 2019-02-23 09:54:17 |
| c806002e-44a3-4b4d-8ec8-61e75ee45999 | Movie         | 3 | 150  | 2019-02-23 09:57:55 | 2019-02-23 09:57:55 |
