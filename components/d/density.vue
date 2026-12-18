<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/igx_h7btn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="12.5" y1="5" y2="5"/><line x1="3" x2="12.5" y1="9.67" y2="9.67"/><line x1="3" x2="12.5" y1="14.33" y2="14.33"/><line x1="3" x2="12.5" y1="19" y2="19"/><line x1="18.5" x2="18.5" y1="5" y2="19"/><path class="igx_h7btn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:density" /></template>
