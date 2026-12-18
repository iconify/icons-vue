<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/ft9vccckv.css';
import '../../css/t/tdm_zvb2y.css';
import '../../css/a/a_uxj1nsa.css';
import '../../css/l/l__y14txh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ft9vccckv"/><path class="tdm_zvb2y"/><line x1="7" x2="7" y1="8.5" y2="14"/><path class="a_uxj1nsa"/><circle class="l__y14txh"/><line x1="6" x2="8" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hotel-key" /></template>
