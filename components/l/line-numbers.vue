<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rn-dlac9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rn-dlac9x"/><line x1="10.5" x2="10.5" y1="3" y2="21"/><line x1="13.5" x2="20.5" y1="7.5" y2="7.5"/><line x1="13.5" x2="18.5" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:line-numbers" /></template>
