Для стилизации проекта в стиле неоморфизм, который характеризуется мягкими тенями, плавными градиентами и плавными переходами, мы будем использовать SCSS. Стиль неоморфизма предполагает использование светлых фонов с мягкими тенями для создания эффекта "выпуклости" элементов интерфейса. Мы также сделаем проект адаптивным для разных устройств с использованием медиазапросов.

### Шаг 1: Общая настройка SCSS

Добавим базовые стили, включая переменные для цветов и теней, которые будут использоваться по всему проекту.

1. В `assets/scss/_variables.scss` создайте переменные для основных цветов и теней:

   ```scss
   // _variables.scss

   // Цвета
   $background-color: #e0e5ec;
   $primary-color: #ffffff;
   $secondary-color: #d1d9e6;
   $shadow-color: rgba(0, 0, 0, 0.1);

   // Тени для элементов
   $light-shadow: 4px 4px 10px rgba(0, 0, 0, 0.1);
   $dark-shadow: -4px -4px 10px rgba(255, 255, 255, 0.7);
   ```

2. Импортируйте эти переменные в основной файл стилей:

   ```scss
   // assets/scss/main.scss

   @import './variables';

   body {
     background-color: $background-color;
     font-family: 'Arial', sans-serif;
     color: #333;
     margin: 0;
     padding: 0;
     display: flex;
     justify-content: center;
     align-items: center;
     height: 100vh;
   }
   ```

### Шаг 2: Стили для элементов в стиле неоморфизм

Теперь добавим стили для основных элементов: кнопок, карточек, форм и т.д.

#### 1. Кнопки

Для кнопок используем мягкие тени, чтобы создать эффект "вдавленных" и "выступающих" элементов.

```scss
// assets/scss/_buttons.scss

.button {
  background-color: $primary-color;
  border: none;
  padding: 12px 24px;
  border-radius: 12px;
  box-shadow: $light-shadow;
  transition: all 0.3s ease;
  font-size: 16px;
  cursor: pointer;

  &:hover {
    box-shadow: $dark-shadow;
  }

  &:active {
    box-shadow: inset 4px 4px 10px rgba(0, 0, 0, 0.1), inset -4px -4px 10px rgba(255, 255, 255, 0.7);
  }
}
```

#### 2. Формы и поля ввода

Для полей ввода используем эффекты неоморфизма с легкими тенями и плавными градиентами.

```scss
// assets/scss/_forms.scss

.input-field {
  background-color: $primary-color;
  border: none;
  border-radius: 12px;
  padding: 10px 20px;
  width: 100%;
  box-shadow: $light-shadow;
  transition: all 0.3s ease;
  font-size: 16px;

  &:focus {
    box-shadow: $dark-shadow;
    outline: none;
  }

  &::placeholder {
    color: #aaa;
  }
}
```

#### 3. Карточки товаров

Для карточек товаров используем аналогичные стили для создания плавного перехода и эффекта "выступающих" элементов.

```scss
// assets/scss/_cards.scss

.card {
  background-color: $primary-color;
  border-radius: 12px;
  box-shadow: $light-shadow;
  padding: 20px;
  width: 300px;
  transition: all 0.3s ease;

  &:hover {
    box-shadow: $dark-shadow;
    transform: translateY(-5px);
  }

  .card-title {
    font-size: 20px;
    font-weight: bold;
  }

  .card-description {
    font-size: 14px;
    color: #666;
  }
}
```

### Шаг 3: Адаптивность для различных устройств

Чтобы проект выглядел хорошо на разных устройствах, добавим медиазапросы для адаптации элементов под мобильные и планшетные устройства.

```scss
// assets/scss/_responsive.scss

// Мобильные устройства
@media (max-width: 768px) {
  body {
    flex-direction: column;
  }

  .button {
    width: 100%;
    padding: 12px;
  }

  .card {
    width: 90%;
    margin: 10px 0;
  }
}

// Планшеты и большие экраны
@media (min-width: 768px) and (max-width: 1200px) {
  .card {
    width: 45%;
    margin: 10px;
  }
}

// Десктопы
@media (min-width: 1200px) {
  .card {
    width: 30%;
  }
}
```

### Шаг 4: Применение стилей в проекте

Теперь, когда у нас есть стили для кнопок, полей ввода и карточек, мы можем применить их в компонентах проекта.

#### Пример компонента с кнопкой и карточками:

```html
<template>
  <div class="checkout-page">
    <h1>Оплата заказа</h1>
    <form>
      <input class="input-field" type="text" placeholder="Имя" required />
      <input class="input-field" type="email" placeholder="Email" required />
      <button class="button">Оплатить</button>
    </form>
    <div class="card">
      <h2 class="card-title">Товар 1</h2>
      <p class="card-description">Описание товара 1</p>
    </div>
    <div class="card">
      <h2 class="card-title">Товар 2</h2>
      <p class="card-description">Описание товара 2</p>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
@import '@/assets/scss/_buttons.scss';
@import '@/assets/scss/_forms.scss';
@import '@/assets/scss/_cards.scss';
@import '@/assets/scss/_responsive.scss';

.checkout-page {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 20px;
}
</style>
```

### Шаг 5: Завершающие штрихи

1. Примените глобальные стили неоморфизма ко всем элементам проекта, где нужно использовать мягкие тени, градиенты и плавные переходы.
2. Протестируйте интерфейс на разных устройствах, чтобы убедиться, что проект адаптируется под экраны разных размеров.

---

Теперь проект будет выглядеть стильно и современно, а также будет адаптироваться под различные устройства с использованием принципов неоморфизма.
