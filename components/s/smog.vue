<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/izc5ejwqy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="izc5ejwqy"/><line x1="3" x2="9" y1="5.5" y2="5.5"/><line x1="4.5" x2="10" y1="9" y2="9"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smog" /></template>
