<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l8c81wbfc.css';
import '../../css/e/e5zoofbil.css';
import '../../css/a/ayxn8vbqc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l8c81wbfc"/><line x1="5.75" x2="18.25" y1="10.5" y2="10.5"/><rect class="e5zoofbil"/><rect class="ayxn8vbqc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:power-rack" /></template>
