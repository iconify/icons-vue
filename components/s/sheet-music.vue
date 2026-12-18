<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dh2ud6bia.css';
import '../../css/r/rpiybcbcp.css';
import '../../css/e/enf1qubqi.css';
import '../../css/m/m2uwvwq2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="7.5" y2="7.5"/><path class="dh2ud6bia"/><circle class="rpiybcbcp"/><circle class="enf1qubqi"/><path class="m2uwvwq2h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sheet-music" /></template>
