<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcv7hfbbv.css';
import '../../css/q/q-bpp-eku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qcv7hfbbv"/><line x1="8.5" x2="8.5" y1="5" y2="19"/><path class="q-bpp-eku"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-input-lock" /></template>
