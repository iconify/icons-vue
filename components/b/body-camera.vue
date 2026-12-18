<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddq1uipss.css';
import '../../css/t/th6c18bzv.css';
import '../../css/g/gmadaybic.css';
import '../../css/s/se-281b6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddq1uipss"/><circle class="th6c18bzv"/><rect class="gmadaybic"/><circle class="se-281b6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:body-camera" /></template>
