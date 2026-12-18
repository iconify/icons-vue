<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b8svtowiy.css';
import '../../css/w/wm1hjgd4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b8svtowiy"/><line x1="5.5" x2="12.5" y1="15" y2="15"/><line x1="18.5" x2="18.5" y1="13" y2="4.5"/><path class="wm1hjgd4m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:font-size-increase" /></template>
