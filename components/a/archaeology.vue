<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tz391wbwz.css';
import '../../css/k/kg3bcgbkw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tz391wbwz"/><line x1="2.75" x2="21.25" y1="20.75" y2="20.75"/><line x1="17.75" x2="20.75" y1="9" y2="3.5"/><path class="kg3bcgbkw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:archaeology" /></template>
