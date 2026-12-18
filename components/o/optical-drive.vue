<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ylmtgm27f.css';
import '../../css/c/ckrpholnh.css';
import '../../css/h/htszbdcbv.css';
import '../../css/e/eu9dhly6s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ylmtgm27f"/><path class="ckrpholnh"/><circle class="htszbdcbv"/><line x1="6" x2="11.5" y1="16.5" y2="16.5"/><circle class="eu9dhly6s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:optical-drive" /></template>
