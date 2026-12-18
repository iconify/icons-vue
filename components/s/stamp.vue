<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2dceybsa.css';
import '../../css/u/uzjyku5co.css';
import '../../css/r/rs1l_uqmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="o2dceybsa"/><path class="uzjyku5co"/><rect class="rs1l_uqmf"/><line x1="5.5" x2="18.5" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stamp" /></template>
