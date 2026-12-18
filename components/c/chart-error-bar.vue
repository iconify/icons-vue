<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/q/qpqqv3b3g.css';
import '../../css/q/q2_lslb1v.css';
import '../../css/b/beel-rkvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><circle class="qpqqv3b3g"/><line x1="8" x2="8" y1="9.5" y2="11.75"/><line x1="8" x2="8" y1="14.25" y2="16.5"/><line x1="6.75" x2="9.25" y1="9.5" y2="9.5"/><line x1="6.75" x2="9.25" y1="16.5" y2="16.5"/><circle class="q2_lslb1v"/><line x1="13" x2="13" y1="5.5" y2="7.25"/><line x1="13" x2="13" y1="9.75" y2="11.5"/><line x1="11.75" x2="14.25" y1="5.5" y2="5.5"/><line x1="11.75" x2="14.25" y1="11.5" y2="11.5"/><circle class="beel-rkvu"/><line x1="18" x2="18" y1="6.5" y2="9.75"/><line x1="18" x2="18" y1="12.25" y2="15.5"/><line x1="16.75" x2="19.25" y1="6.5" y2="6.5"/><line x1="16.75" x2="19.25" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-error-bar" /></template>
