<script >

export default {
  data() {
    return {
      //25 №1
      showParagraphs: true,



      //26 №1
      showText: true,

      //27 №1
      items: [1, 2, 3, 4, 5],
      //28 №1
      arr: ['x', 'y', 'z'],
      //29 №1-2-3-4
      users:{
      user1: '100$',
      user2: '200$',
      user3: '300$',
      },

      //30 №1
      items1: [1, 2, 3],


      //31 №1-
      hrefs: [
        {href: '1.html', text: 'text1'},
        {href: '2.html', text: 'text2'},
        {href: '3.html', text: 'text3'},
      ],
      products: [
        {
          name: 'product1',
          price: 100,
          quantity: 5
        },
        {
          name: 'product2',
          price: 200,
          quantity: 4
        },
        {
          name: 'product3',
          price: 300,
          quantity: 3
        },
      ],
      //32 №1

    }
  },
  methods: {
    //25 №1
    toggleParagraphs() {
      this.showParagraphs = false
    },

    //26 №1
    toggleText() {
      this.showText = !this.showText
    },

}
}
</script>

<template>
  <!--25 №1-->
  <div>
    <template v-if="showParagraphs">
      <p>Абзац 1</p>
      <p>Абзац 2</p>
      <p>Абзац 3</p>
    </template>
    <button @click="toggleParagraphs">Скрыть абзацы</button>
  </div>

  <!--26 №1-->
  <div>
    <p v-show="showText">Какой-то текст который будет тоглиться</p>
    <button @click="toggleText">Тык</button>
  </div>
  <!-- №2-3-4
    Если бы я использовал v-if:
    - Абзац бы полностью удалялся из DOM
    - При каждом нажатии создавался заново
    - Это затратно, если нажимать часто

    А v-show:
    - Абзац всегда остается в DOM
    - Просто прячется/показывается через CSS
    - Быстрее работает при частых нажатиях

    Для кнопки "тогл" (частое нажатие) - v-show подходит лучше

    v-show — мощная, но имеет 3 главных "нельзя":

1Нельзя на <template>

2Нельзя с v-else

3Нельзя, если элемент не должен существовать в DOM изначально
-->
  <!-- Перебор массивов в Vue 27 -->
  <div>
    <!-- 27 №1 -->
    <div v-for="item in items" :key="item">
      {{ item }}
    </div>
  </div>

  <!-- 27 №2 -->
  <div>

    <div v-for="item in items" :key="item">
      Квадрат числа {{ item }} = {{ item * item }}
    </div>
  </div>
  <!-- 27 №3 -->
  <ul>

    <li v-for="item in items" :key="item">
      {{ item }}
    </li>
  </ul>


  <!-- 28 №1-->
  <ul> ПРИВЕТ
    <li  v-for="( key) in arr">
      {{ key  }} </li>
  </ul>


  <!-- 29 №1-->
  <ul>
    <li  v-for="(value) in users" :key="value">
      {{ value }} </li>
  </ul>

  <!-- 29 №2-->
  <ul>
    <li  v-for="(value, index,) in users" :key="value">
      {{index}} - {{ value }}   </li>
  </ul>
  <!-- 29 №3-->
  <ul>
    <li  v-for="(value, index,elem) in users" :key="value">
      {{index}} - {{ value }} - {{elem}}    </li>
  </ul>
  <!-- 29 №4-->
  <ul>
    <li  v-for="(value, index,elem) in users" :key="value">
      {{index}} - {{ value }} - {{elem + 1}}    </li>
  </ul>

  <!-- 30 №1-->
  <div>
    <div v-for="item1 in items1" :key="item1">
      <p>{{ item1 }}</p>
      <p v-if="item1 !== items1[items1.length - 1]" class="divider"></p>
    </div>
  </div>
  <!-- 30 №2-->
  <UL>
    <li v-for="item1 in items1" :key="item1">
      <p>{{ item1 }}</p>
      <p v-if="item1 !== items1[items1.length - 1]" class="divider"></p>
    </li>
  </UL>

  <!-- 31 №1-->
  <ul>
    <li v-for="link in hrefs" :key="link.href">
      <a :href="link.href">{{ link.text }}</a>
    </li>
  </ul>
  <!-- 31 №2-->
  <table border="1">

    <thead>
    <tr>
      <th>Название</th>
      <th>Цена</th>
      <th>Количество</th>
    </tr>
    </thead>

    <tbody>
    <tr v-for="product in products" :key="product.name">
      <td>{{ product.name }}</td>
      <td>{{ product.price }}</td>
      <td>{{ product.quantity }}</td>
    </tr>
    </tbody>
  </table>

  <!-- 32 №1-->
  <div>
    <!-- v-for="num in 30" - цикл повторится 30 раз -->
    <p v-for="num in 30" :key="num">
      {{ num }}
    </p>
  </div>
</template>

<style scoped>
.divider {
  height: 1px;
  background-color: #ccc;
  margin: 10px 0;
}
</style>