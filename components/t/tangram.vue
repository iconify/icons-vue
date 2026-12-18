<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ysnrr8bfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ysnrr8bfy"/><line x1="4.34" x2="16.38" y1="4.34" y2="16.38"/><line x1="19.66" x2="12" y1="4.34" y2="12"/><line x1="4.34" x2="12" y1="19.66" y2="12"/><line x1="12" x2="20.75" y1="20.75" y2="12"/><line x1="16.38" x2="20.75" y1="7.63" y2="12"/><line x1="7.63" x2="16.38" y1="16.38" y2="16.38"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tangram" /></template>
