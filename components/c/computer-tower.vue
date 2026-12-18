<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vemkwm-0n.css';
import '../../css/s/se-281b6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vemkwm-0n"/><line x1="9" x2="15" y1="7" y2="7"/><line x1="9" x2="15" y1="10.5" y2="10.5"/><circle class="se-281b6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:computer-tower" /></template>
