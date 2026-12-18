<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jzc7xyboi.css';
import '../../css/a/abnkn912c.css';
import '../../css/p/p871-uwix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jzc7xyboi"/><path class="abnkn912c"/><line x1="10.5" x2="10.5" y1="13.5" y2="21"/><path class="p871-uwix"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-model" /></template>
