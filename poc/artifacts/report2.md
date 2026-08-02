# TuneRouter PoC Report

## 方針

このPoCでは、下流アプリのRouterカテゴリに合わせた分類データをローカルJSONで管理し、`Qwen/Qwen2.5-0.5B` をLoRAでFine-Tuningします。

## データ件数

| split | Storage | Network | Coding | Security | Database | General | total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| train | 3 | 4 | 667 | 1244 | 182 | 700 | 2800 |
| dev | 1 | 1 | 148 | 265 | 35 | 150 | 600 |
| test | 1 | 1 | 151 | 268 | 29 | 150 | 600 |

## 精度

| split | accuracy | macro_f1 | correct / total |
| --- | ---: | ---: | ---: |
| test | 0.308 | 0.187 | 185 / 600 |

## Test Confusion Matrix

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 0 | 0 | 1 | 0 | 0 | 0 |
| Network | 0 | 0 | 1 | 0 | 0 | 0 |
| Coding | 20 | 4 | 107 | 2 | 18 | 0 |
| Security | 11 | 15 | 141 | 21 | 62 | 18 |
| Database | 3 | 2 | 18 | 0 | 5 | 1 |
| General | 5 | 1 | 74 | 1 | 17 | 52 |

## 誤分類例

- `Coding` -> `Database` (0.641): Reorganize the given Python code such that two functions are created. def greet_to(name): """Print a greeting to the name provided.""" # assert name is a string assert isinstance(name, str), "name must be a string" print("Hello, " + name + "!")
- `Coding` -> `Database` (0.935): Write a Python expression to compute the exponential of a given number. x = 3
- `Coding` -> `Network` (0.336): Create a JavaScript program to provide real-time search results for a given list of elements. list = [“Apple”, “Banana”, “Orange”]
- `Database` -> `Coding` (0.852): Write a SQL query to output the IDs of all employees working in the same department as employee with ID 10.
- `Coding` -> `Database` (0.650): Process the curl request and output a JSON from it. curl --location --request GET 'https://api.example.com/user/12'
- `Coding` -> `Storage` (0.947): Create a function to find a pair of elements in an array whose sum matches the given target. numbers = [1, 2, 3, 4, 5], target = 6
- `Coding` -> `Database` (0.997): Create a function to capitalize all the words of a sentence. sentence = "this is a test"
- `Coding` -> `Storage` (0.553): Assign a class of 'active' to the last <a> element in the given HTML code. <div> <a href="#">Home</a> <a href="#">About</a> <a href="#">Contact</a> </div>
- `Coding` -> `Storage` (0.585): Design a JavaScript function to convert the given number in scientific notation. 1000.003
- `Database` -> `Coding` (0.947): Write a SQL query to calculate the average age of customers who have purchased items from a store.
- `Coding` -> `Security` (0.644): Write a JS code that returns the items in an alphabetical order. let items = ["Cat", "Dog", "Elephant", "Rabbit", "Fox"]
- `Storage` -> `Coding` (0.773): Create a basic REST API for getting information about weather for specific cities. 3 cities with their respective latitude and longitude: - New York City (40.7128°N, 74.0060°W) - Los Angeles (34.0522°N, 118.2437°W) - San Francisco (37.7749°N, 122.4194°W)
- `Coding` -> `Database` (0.971): Develop a custom API endpoint for an online store using Node.js.
- `Database` -> `Network` (0.653): Write a SQL query to find all teachers with more than 10 years of experience.
- `Database` -> `Storage` (0.676): Write a code to search a list of integers and print the index of the first matched item. nums=[4, 7, 1, 2, 5], target=7
- `Coding` -> `Database` (0.997): Arrange the following characters in a valid Python expression. <, 1, %, (
- `Coding` -> `Database` (0.574): Create an algorithm that will search for a key-value pair in an object. searchKey='c' object= { "a": 1, "b": 2, "c": 3, "d": 4, "e": 5 }
- `Coding` -> `Database` (0.998): Write a function in Python to shuffle an array. [1, 2, 3, 4, 5, 6]
- `Coding` -> `Storage` (0.518): Design a function that will print out the leap years in a given interval From 2015 to 2050
- `Coding` -> `Database` (0.579): Suggest a code that takes a two-dimensional array as input and flattens it. arr = [[1,2],[3,4],[5,6]]

## 次の判断

- カテゴリ境界が下流アプリのRouter設定と一致しているか、実データで確認する
- 必要なら運用ログやレビュー済み質問を同じJSONスキーマに追加する
- Qwen2.5-0.5BのLoRA FT結果で誤分類例を見る
- 精度が不足する場合は、データ境界、学習率、epoch、LoRA rank、入力テンプレートを調整する
- 回答品質採点とOracleラベル生成は、複数モデル運用の価値が見えてから追加する
