<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z20rmvbfv.css';
import '../../css/l/lh_d7eb-v.css';
import '../../css/t/tili_qbfc.css';
import '../../css/l/l19oqabzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="z20rmvbfv"/><circle class="lh_d7eb-v"/><circle class="tili_qbfc"/><path class="l19oqabzb"/><line x1="3" x2="21" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:queue" /></template>
