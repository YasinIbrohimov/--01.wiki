<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CyberGuard — Вход</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="card">
    <h1>🛡️ CyberGuard</h1>
    <p class="subtitle">Вход в систему</p>

    <form id="loginForm" novalidate>
      <div class="field">
        <label for="login">Логин</label>
        <input type="text" id="login" name="login" maxlength="20" autocomplete="username" placeholder="student_01">
        <small class="error" id="loginError"></small>
      </div>

      <div class="field">
        <label for="password">Пароль</label>
        <input type="password" id="password" name="password" maxlength="64" autocomplete="current-password" placeholder="Минимум 8 символов">
        <small class="error" id="passwordError"></small>
      </div>

      <div class="message" id="formMessage" role="alert"></div>

      <button type="submit" id="submitBtn">Войти</button>
    </form>

    <details class="rules">
      <summary>Правила валидации</summary>
      <ol>
        <li>Логин не пустой, только латиница, цифры, «_» и «.», 4–20 символов.</li>
        <li>Пароль не пустой, минимум 8 символов.</li>
        <li>Максимальная длина: логин — 20, пароль — 64 символа.</li>
        <li>Запрещены символы &lt; &gt; " ' ; -- (защита от XSS и SQL-инъекций).</li>
        <li>После 5 неудачных попыток вход блокируется на 15 минут.</li>
      </ol>
      <p class="demo">Демо-данные: <b>student_01</b> / <b>CyberGuard2026</b></p>
    </details>
  </main>

  <script src="script.js"></script>
</body>
</html>