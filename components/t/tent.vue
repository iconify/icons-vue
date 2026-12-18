<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t1lg_lb8i.css';
import '../../css/u/u56sy5bbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t1lg_lb8i"/><line x1="2.75" x2="21.25" y1="20" y2="20"/><path class="u56sy5bbe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tent" /></template>
