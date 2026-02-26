# Webtest_search
マクロマンでの検索サイト
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>簡易検索テストサイト</title>
    <style>
        body { font-family: sans-serif; margin: 40px; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ccc; padding: 10px; text-align: left; }
        th { background-color: #f4f4f4; }
        .search-box { margin-bottom: 20px; }
    </style>
</head>
<body>

    <h2>商品検索テスト</h2>

    <div class="search-box">
        <input type="text" id="searchInput" placeholder="キーワードを入力（例: りんご）">
        <button onclick="searchData()">検索</button>
    </div>

    <table id="resultTable">
        <thead>
            <tr>
                <th>ID</th>
                <th>商品名</th>
                <th>価格</th>
            </tr>
        </thead>
        <tbody>
            </tbody>
    </table>

    <script>
        // テスト用データ
        const data = [
            { id: 1, name: "りんご", price: "150円" },
            { id: 2, name: "バナナ", price: "100円" },
            { id: 3, name: "オレンジ", price: "120円" },
            { id: 4, name: "りんご飴", price: "300円" }
        ];

        function searchData() {
            const input = document.getElementById('searchInput').value;
            const tbody = document.querySelector('#resultTable tbody');
            tbody.innerHTML = ""; // 前の結果をクリア

            const filteredData = data.filter(item => item.name.includes(input));

            filteredData.forEach(item => {
                const row = `<tr>
                    <td>${item.id}</td>
                    <td>${item.name}</td>
                    <td>${item.price}</td>
                </tr>`;
                tbody.innerHTML += row;
            });
        }
    </script>
</body>
</html>
