<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nm1_dpmcl.css';
import '../../css/e/e8fu1lpki.css';
import '../../css/l/ll4-bqbud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nm1_dpmcl"/><path class="e8fu1lpki"/><line x1="8" x2="14" y1="4.25" y2="3.25"/><path class="ll4-bqbud"/><line x1="6.5" x2="14.5" y1="13" y2="13"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fire-extinguisher" /></template>
