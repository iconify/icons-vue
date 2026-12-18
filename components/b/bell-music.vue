<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y-4p789tp.css';
import '../../css/y/yluhzk4ib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y-4p789tp"/><circle class="yluhzk4ib"/><line x1="11.5" x2="11.5" y1="13.25" y2="7.25"/><line x1="11.5" x2="14" y1="7.25" y2="8.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-music" /></template>
