<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cpxbxhpwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cpxbxhpwx"/><line x1="17.32" x2="20.6" y1="8.27" y2="5.98"/><line x1="6.68" x2="3.4" y1="15.73" y2="18.02"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rolling-pin" /></template>
