<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xdn163b6f.css';
import '../../css/v/vdcx50lsv.css';
import '../../css/f/fzat2fbrb.css';
import '../../css/m/mry8a9dwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xdn163b6f"/><circle class="vdcx50lsv"/><circle class="fzat2fbrb"/><path class="mry8a9dwc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:reactions" /></template>
