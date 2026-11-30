<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/d/dpsig8b9x.css';
import '../../css/z/z8pl0nviv.css';
import '../../css/k/ka0oydbdt.css';
import '../../css/o/oge_lhbou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGaKDPiKRX" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="dpsig8b9x"/><path class="z8pl0nviv"/></mask><g mask="url(#SVGaKDPiKRX)"><path class="ka0oydbdt"/><path class="oge_lhbou"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-question-filled" /></template>
