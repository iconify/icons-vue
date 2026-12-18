<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x_3l3pbhh.css';
import '../../css/f/fz_kb7b0z.css';
import '../../css/h/h4wv30brt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x_3l3pbhh"/><circle class="fz_kb7b0z"/><circle class="h4wv30brt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eyes" /></template>
