<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yur-fc_bt.css';
import '../../css/t/tm5yplbsn.css';
import '../../css/b/ban3khbqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yur-fc_bt"/><path class="tm5yplbsn"/><line x1="12" x2="12" y1="13.75" y2="17.25"/><path class="ban3khbqi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:retro-microphone" /></template>
