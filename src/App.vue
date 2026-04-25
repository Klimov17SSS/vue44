<script>

export default {
  data() {
    return {
      // 25. Условные группы
      isAuth: true,

      // 27. Перебор массивов
      arr: ['a', 'b', 'c'],

      // 29. Перебор объектов
      obj: {a: 1, b: 2, c: 3},

      //31. Перебор массива объектов в Vue
      users: [
        {
          name: 'Имя номер 1',
          surname:'Фамилия номер 1',
        },
        {
          name: 'Имя номер 1',
          surname:'Фамилия номер 1',
        },
        {
          name: 'Имя номер 1',
          surname:'Фамилия номер 1',
        },
      ],
      //33. Условия в циклах Vue
      arr1:[1,2,3,4,5],
      //37. Атрибут class
      str:'active valid',

     //38. Объект с css классами
      obj1:{
        active:true,
        valid:false,
      },
      //39. Реактивность объекта с css классами

      styles:{
        done:false,
      },

      //41. CSS классы через Data
      isActive:true,
      hasError:true,

      //43.Двусторонняя привязка данныйх к input
      message:'hello',

      //44. Получение данных формы по событию в Vue
      num:0,
      res:0,

     //45. Работа с textarea в Vue
      text: '',
    }

  },
  methods:{
    add: function (){
      this.arr.push('xxx');
    },
    setDone: function (){
      this.styles.done =true;
    },
    calc: function (){
      this.res=this.num ** 2;
    }

  }
}

</script>

<template>
  <div>Привет</div>

  <!-- 25. Условные группы -->
  <br>
  <template v-if="isAuth">
    <p>+++</p>
    <p>+++</p>
    <p>+++</p>
  </template>

  <!-- 26. Директива v-show - как и v-if, только всегда отрисовывается и остается в
   дереве DOM, а переключает лишь его CSS свойство display -->
  <br>
  <p v-show="isAuth">v-show</p>

  <!-- 27. Перебор массивов в Vue -->
  <br>
  <p v-for="elem in arr">{{ elem }}</p>

  <!-- 28. Получение ключей при переборе массивов в Vue -->
  <br>
  <p v-for="(elem, key) in arr">
    {{ key + 1 }} {{ elem }}
  </p>

  <!-- 29. Перебор объектов в Vue -->
  <br>
  <p v-for="elem in obj">
    {{ elem }}
  </p>

  <p v-for="(elem, key) in obj">
    {{ key }} {{ elem }}
  </p>

  <p v-for="(elem, key, index) in obj">
    {{ index }} {{ key }} {{ elem }}
  </p>

  <!-- 30. Перебор группы тегов в Vue -->
  <br>
  <template v-for="elem in arr">
    <p>{{elem}}</p>
    <hr>
  </template>

  <!-- 31. Перебор массива объектов в Vue -->
<br>
  <p v-for="user in users">
    {{user.name}}
    {{user.surname}}
  </p>

  <!-- 32. Цикл в диапозоне Vue -->
  <p v-for="num in 10">
    {{num}}
  </p>

  <!-- 33. Условия в циклах -->
 <ul>
   <li v-for="elem in arr1">
     {{elem}}
   </li>
 </ul>

  <ul>
    <template v-for="elem in arr1">
    <li v-if="elem % 2 ===  0">
      {{elem}}
    </li>
    </template>
  </ul>

  <!-- 34. Атрибут Key -->
  <p v-for="user in users"
     :key="user.id">
    {{user.name}}
    {{user.surname}}
  </p>

  <!-- 35. Реактивность массивов в  Vue-->
<br>
  <p v-for="elem in arr">
    {{elem}}
  </p>
  <button @click="add">Добавить</button>


  <!--37 Атрибут class-->
  <p :class="str">Какой-то текст</p>

  <!--38 Объект с css классами-->
  <br>
  <p :class="obj1">Другой какой-то текст</p>


  <p :class="styles">Еще какой-то текст</p>
  <button @click="setDone">Спрятать</button>

  <!--40. Инлайн объект с CSS классами в Vue-->
  <p :class="{active:true, error:true, 'has-error':true}">Новый текст</p>

  <!--41. css классы через data-->
  <p :class="{active: isActive, error:hasError}">Добрый дядя</p>

  <!--42. Стилизация через атрибут  style-->
  <p :style="{color: 'red', border:'1px solid green','font-size':'30px', fontsize:'20px'}">Стилизация</p>

  <!--ФОРМЫ-->
  <!--43. Двусторонняя привязка к input-->

  <input v-model="message">
  <p>{{message}}</p>

  <!--44. Получение данных формы по событию в Vue-->
  <p>{{res}}</p>
  <input v-model="num">
  <button v-on:click="calc">Работать</button>

  <!--45. Работа с textarea в Vue-->
<textarea v-model="text"></textarea>
  <p>{{text}}</p>

</template>

<style scoped>
/* 36. Стилизация компонентов в фреймворке Vue*/
p{
  color:red;
}
/* 38. Атрибут class в фреймверке Vue*/
.active{
  color:green;
}
/* 37. Атрибут class в фреймверке Vue*/
.valid{
  text-decoration: underline;
}
/* 39. Реактивность  объекта с CSS классами */
p.done{
  text-decoration: line-through;
}

/* 39. Инлайн  объект с css классами в Vue */
.error{
  text-align: center;
}
.has-error{
  font-size: 30px;
}
</style>
