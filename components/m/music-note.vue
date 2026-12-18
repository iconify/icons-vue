<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v_p5t7bgj.css';
import '../../css/g/gnuwisbti.css';
import '../../css/e/es66z4b7i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v_p5t7bgj"/><path class="gnuwisbti"/><path class="es66z4b7i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:music-note" /></template>
