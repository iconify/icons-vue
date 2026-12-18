<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k9g7d5gom.css';
import '../../css/e/ef1-ax48n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k9g7d5gom"/><line x1="9.67" x2="13.06" y1="13.24" y2="17.58"/><line x1="14.33" x2="10.94" y1="13.24" y2="17.58"/><path class="ef1-ax48n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:maracas" /></template>
