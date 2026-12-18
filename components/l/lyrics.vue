<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlq2e72ak.css';
import '../../css/s/su3ccvbfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="13.5" y1="5" y2="5"/><line x1="3.5" x2="13.5" y1="10.5" y2="10.5"/><line x1="3.5" x2="9" y1="16" y2="16"/><circle class="vlq2e72ak"/><path class="su3ccvbfq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lyrics" /></template>
