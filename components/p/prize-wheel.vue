<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/woeawhbwm.css';
import '../../css/l/lf4la1vok.css';
import '../../css/a/as3zkyj9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="woeawhbwm"/><circle class="lf4la1vok"/><line x1="11.25" x2="8.25" y1="10.2" y2="5"/><line x1="12.75" x2="15.75" y1="10.2" y2="5"/><line x1="13.5" x2="19.5" y1="11.5" y2="11.5"/><line x1="12.75" x2="15.75" y1="12.8" y2="18"/><line x1="11.25" x2="8.25" y1="12.8" y2="18"/><line x1="10.5" x2="4.5" y1="11.5" y2="11.5"/><path class="as3zkyj9k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:prize-wheel" /></template>
