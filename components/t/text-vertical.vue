<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/onj3pfmqf.css';
import '../../css/u/uwcbui_hk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="onj3pfmqf"/><line x1="17" x2="17" y1="4" y2="19.5"/><path class="uwcbui_hk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-vertical" /></template>
