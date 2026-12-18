<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ipu-w0b4j.css';
import '../../css/k/ko7ek0b5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="3" y2="21"/><line x1="18.36" x2="5.64" y1="5.64" y2="18.36"/><line x1="21" x2="3" y1="12" y2="12"/><line x1="18.36" x2="5.64" y1="18.36" y2="5.64"/><path class="ipu-w0b4j"/><path class="ko7ek0b5y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spider-web" /></template>
