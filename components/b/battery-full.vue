<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m5-a-fbjt.css';
import '../../css/h/h51x-o_ru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m5-a-fbjt"/><path class="h51x-o_ru"/><line x1="7" x2="7" y1="10" y2="14"/><line x1="10.5" x2="10.5" y1="10" y2="14"/><line x1="14" x2="14" y1="10" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:battery-full" /></template>
