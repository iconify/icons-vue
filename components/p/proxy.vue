<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nqpmh2b2x.css';
import '../../css/g/geq7ekb_m.css';
import '../../css/c/c1lhzj1ef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nqpmh2b2x"/><line x1="10.5" x2="13.5" y1="9.5" y2="9.5"/><line x1="10.5" x2="13.5" y1="12.5" y2="12.5"/><circle class="geq7ekb_m"/><circle class="c1lhzj1ef"/><line x1="5.75" x2="8" y1="12" y2="12"/><line x1="16" x2="18.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:proxy" /></template>
