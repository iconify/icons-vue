<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zn5nmabvp.css';
import '../../css/i/i5kkucywz.css';
import '../../css/r/r3p7r4dou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zn5nmabvp"/><path class="i5kkucywz"/><circle class="r3p7r4dou"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mini-pc" /></template>
