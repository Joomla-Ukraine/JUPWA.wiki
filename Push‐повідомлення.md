## Налаштування Firebase

### Створення проєкту в Firebase

* Відкриваємо посилання https://console.firebase.google.com/u/0/
* Натискаємо на кнопку «Create a Firebase project»
* Називаємо проєкт
* На наступному кроці вимикаємо «Enable Gemini in Firebase»
* Якщо обрали Google Analytics, то потрібно буде обрати акаунт сайту в Google Analytics
* Чекаємо поки проєкт «приготується».

### Отримання apiKey, projectId, messagingSenderId та інших параметрів Firebase

* Клацни на шестерню поруч з пунктом Project Overview → Project settings
* Тут в Project settings на вкладці General нижче є Your apps та обираємо Web app (3 синя кнопка)
* Натискаємо на цю кнопку та називаємо свій App
* Отримуємо для JS параметри firebaseConfig

З цього коду ми беремо firebaseConfig. Приклад:
```js
const firebaseConfig = {
  apiKey: "***",
  authDomain: "***.firebaseapp.com",
  projectId: "***",
  storageBucket: "***.firebasestorage.app",
  messagingSenderId: "***",
  appId: "***",
  measurementId: "***"
};
```

Заповнюємо наступні поля в налаштуваннях плагіну: apiKey, projectId, messagingSenderId, appId, measurementId.

### Генерація vapidKey та privateKey

* У Project settings переходимо на вкладку Cloud Messaging
* Знизу бачимо Web configuration > Web Push certificates
* Натискаємо на кнопку «Generate key pair»
* Копіюємо Key pair та вставляємо у поле vapidKey
* У колонці Action натискаємо на 3 вертикальні точки та натискаємо на «Show private key»
* Копіюємо код та в плагіні заповнюємо поле privateKey

### Генерація Firebase Service Account (файл serviceAccountKey.json)

* Переходимо у вкладку Service Accounts 
* У Firebase Admin SDK натискаємо на кнопку «Generate new private key»
* Підтверджуємо, натисканням на кнопку «Generate key»
* Завантажуємо файл
* Відкриваємо файл у текстовому редакторі, копіюємо вміст та вставляємо в поле плагіну «Firebase Service Account». Зберігаємо налаштування плагіну.