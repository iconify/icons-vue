<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qj-2ax_bq.css';
import '../../css/z/zcru9pbop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qj-2ax_bq"/><line x1="9" x2="21" y1="9" y2="9"/><line x1="9" x2="21" y1="15" y2="15"/><line x1="5" x2="5" y1="3.5" y2="20.5"/><path class="zcru9pbop"/><line x1="3.5" x2="6.5" y1="9" y2="9"/><line x1="3.5" x2="6.5" y1="15" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-distribute-rows" /></template>
