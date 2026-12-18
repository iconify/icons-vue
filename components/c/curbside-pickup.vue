<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lv_zqbctz.css';
import '../../css/j/jk2moeu3j.css';
import '../../css/x/x6wnlybna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lv_zqbctz"/><circle class="jk2moeu3j"/><circle class="x6wnlybna"/><line x1="8.75" x2="15.25" y1="19" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:curbside-pickup" /></template>
