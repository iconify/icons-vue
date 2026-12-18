<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wn9q_d16j.css';
import '../../css/t/t4dhpqbzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wn9q_d16j"/><line x1="7.5" x2="5.5" y1="13" y2="3.5"/><line x1="7.5" x2="7.5" y1="13" y2="19.81"/><line x1="15.5" x2="15.5" y1="13" y2="20.09"/><path class="t4dhpqbzm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rocking-chair" /></template>
