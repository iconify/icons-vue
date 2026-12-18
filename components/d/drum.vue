<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jmkb7_dyy.css';
import '../../css/k/kol7-bcbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jmkb7_dyy"/><path class="kol7-bcbf"/><line x1="5" x2="16" y1="3.5" y2="7.75"/><line x1="19" x2="8" y1="3.5" y2="7.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:drum" /></template>
