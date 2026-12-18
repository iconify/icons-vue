<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/skt8xiv2c.css';
import '../../css/w/wwqfdebgh.css';
import '../../css/f/fcboihb9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="skt8xiv2c"/><path class="wwqfdebgh"/><line x1="9.5" x2="9.5" y1="11" y2="17"/><path class="fcboihb9j"/><line x1="14.5" x2="14.5" y1="10.5" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:restaurant-menu" /></template>
