<template>
    <div>
        <h1>车的信息</h1>
        <h2>车的名称: {{car.name}}</h2>
        <h2>车的价格: {{car.price}}</h2>
        <h2>车的颜色: {{car.color}}</h2>
        <button @click="changeColor">改变颜色</button>
        <button @click="changePrice">改变价格</button>
        <h2>游戏列表</h2>
        <ul>
            <li v-for="game in games" :key="game.id">{{game.name}}</li>
        </ul>
        <button @click="addGame">添加游戏</button>
    </div>
</template>


<script lang="ts" setup>

import { reactive } from 'vue'
let car = reactive({
    name: '奔驰',
    price: 1000000,
    color: '黑色'
})

let games = reactive([
    {
        id:'1',
        name: '王者荣耀',
        price: 100
    },
    {
        id:'2',
        name: '英雄联盟',
        price: 200
    }
])

// 定义方法
function showInfo(){
    alert(car.name)
}
// 定义方法
function changeColor(){
    car.color = '红色'
}
// 定义方法
function changePrice(){
    // 响应式数据的修改必须通过.value来修改
    car.price += 1500
}

// 定义方法
function addGame(){
    games.push({
        id:'3',
        name: '新游戏',
        price: 300
    })
}
</script>