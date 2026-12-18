<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1g1kpbaz.css';
import '../../css/b/bczl-sbct.css';
import '../../css/o/okuoknbrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b1g1kpbaz"/><path class="bczl-sbct"/><line x1="6.25" x2="17.75" y1="12.5" y2="12.5"/><path class="okuoknbrh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:basketball-hoop" /></template>
