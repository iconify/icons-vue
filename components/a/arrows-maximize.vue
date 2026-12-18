<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tg8i7isgl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="9.5" x2="4" y1="9.5" y2="4"/><line x1="14.5" x2="20" y1="9.5" y2="4"/><line x1="14.5" x2="20" y1="14.5" y2="20"/><line x1="9.5" x2="4" y1="14.5" y2="20"/><path class="tg8i7isgl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-maximize" /></template>
