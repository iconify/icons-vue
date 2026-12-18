<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zd0wcmbxx.css';
import '../../css/m/mp70m5fqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zd0wcmbxx"/><line x1="7.83" x2="16.17" y1="11.5" y2="11.5"/><rect class="mp70m5fqs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-color" /></template>
