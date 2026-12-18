<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v5_wj-bft.css';
import '../../css/e/e-h6owwwb.css';
import '../../css/q/qj_4scbil.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v5_wj-bft"/><path class="e-h6owwwb"/><line x1="6.5" x2="11.5" y1="7.5" y2="7.5"/><line x1="6.5" x2="10" y1="10.5" y2="10.5"/><rect class="qj_4scbil"/><line x1="6.5" x2="6.5" y1="14" y2="17.5"/><line x1="9.5" x2="9.5" y1="14" y2="17.5"/><line x1="12.5" x2="12.5" y1="14" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shipping-label" /></template>
