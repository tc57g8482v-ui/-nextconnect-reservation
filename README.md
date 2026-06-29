<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Next Connect 予約</title>

<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">

<h1>Next Connect</h1>
<p>ご予約フォーム</p>

<form id="bookingForm">

<input type="text" id="name" placeholder="お名前" required>

<input type="tel" id="phone" placeholder="電話番号" required>

<input type="email" id="email" placeholder="メールアドレス" required>

<label>希望日</label>
<input type="date" id="date" required>

<label>希望時間</label>
<input type="time" id="time" required>

<textarea
id="message"
placeholder="相談内容・ご要望"
rows="5"></textarea>

<button type="submit">
予約する
</button>

</form>

<div id="result"></div>

</div>

<script src="script.js"></script>

</body>
</html>
