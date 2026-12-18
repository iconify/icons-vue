<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qj-2ax_bq.css';
import '../../css/n/n27olmbsd.css';
import '../../css/i/ir6zbobvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qj-2ax_bq"/><line x1="15" x2="15" y1="3" y2="21"/><line x1="3" x2="21" y1="12" y2="12"/><line x1="5" x2="5" y1="9.5" y2="5.5"/><path class="n27olmbsd"/><line x1="5" x2="5" y1="14.5" y2="18.5"/><path class="ir6zbobvs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-row-height" /></template>
