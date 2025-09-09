<template>
  <div>
    <div class="person">
        <h2>姓名:{{name}}</h2>
        <h2>年龄:{{age}}</h2>
        <button @click="showHeight">查看身高</button>
        <button @click="changeAge">改变年龄</button>
        <button @click="changeName">改变姓名</button>
    </div>
  </div>
</template>

<!-- <script lang="ts">
    export default {
        name: 'Person',
        //  vue2 写法
        // data(){
        //     return {
        //         name: '张三',
        //         age: 18,
        //         sex: '男',
        //         height: 1.88
        //     }
        // },
        // methods: {
        //     showHeight(){
        //         alert(this.height)
        //     },
        //     changeAge(){
        //         this.age = 20
        //     },
        //     changeName(){
        //         this.name = '李四'
        //     }
        // }
        beforeCreate(){
            //beforeCreate 组件实例化之前调用
            console.log('beforeCreate')
        },
        setup(){
            //setup 组件实例化之前调用,在beforeCreate之前调用
            console.log('setup')
            //console.log(this) //undefined,vue3中弱化this了
             let name = '张三' //注意此时的name不是响应式的
             let age = 18 //注意此时的age不是响应式的
             let sex = '男' //注意此时的sex不是响应式的
             let height = 1.8 //注意此时的height不是响应式的

             //方法
             function showHeight(){
                alert(height)
             }
             function changeAge(){
                age = 20
             }
             function changeName(){
                name = '李四'
             }
             //返回数据
             return{
                name,
                age,
                sex,
                height,
                showHeight,
                changeAge,
                changeName
             }
        }
    }
</script> -->

<script lang="ts" setup>
import { ref } from 'vue'
//ref 函数: 定义响应式数据
let name = ref('张三')
let age = ref(18)
let sex = '男'
let height =1.8
// 定义方法
function showHeight(){
    alert(height)
}
function changeAge(){
    age.value = 20
}
function changeName(){
    name.value = '李四'
}
</script>


<style scoped>
    .person {
        width: 1200px;
        height: 200px;
        background-color: pink;
    }
</style>