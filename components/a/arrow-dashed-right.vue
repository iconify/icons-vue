<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n-5xw6n1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="4.5" y1="12" y2="12"/><line x1="9" x2="10.5" y1="12" y2="12"/><line x1="15" x2="20" y1="12" y2="12"/><path class="n-5xw6n1b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-dashed-right" /></template>
