<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i46glybkh.css';
import '../../css/g/gdisqkb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i46glybkh"/><line x1="8.5" x2="15.5" y1="8" y2="8"/><path class="gdisqkb5z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:receipt-search" /></template>
