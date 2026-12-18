<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ulrfv05mm.css';
import '../../css/x/xy7lfgbmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ulrfv05mm"/><path class="xy7lfgbmn"/><line x1="4.5" x2="15" y1="20.25" y2="20.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-bounce" /></template>
