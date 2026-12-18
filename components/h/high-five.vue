<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z4z8xsu7q.css';
import '../../css/m/ma26w3bad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z4z8xsu7q"/><path class="ma26w3bad"/><line x1="12" x2="12" y1="2.75" y2="4.25"/><line x1="8.75" x2="9.5" y1="3.25" y2="4.5"/><line x1="15.25" x2="14.5" y1="3.25" y2="4.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:high-five" /></template>
