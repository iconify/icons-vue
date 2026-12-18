<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zkixovt1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zkixovt1i"/><line x1="17.3" x2="18.8" y1="11.58" y2="14.18"/><line x1="12" x2="12" y1="13" y2="16"/><line x1="6.7" x2="5.2" y1="11.58" y2="14.18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eye-closed" /></template>
