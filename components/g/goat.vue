<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sxxn-vbgt.css';
import '../../css/l/llc6mabsz.css';
import '../../css/o/ojea60bmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sxxn-vbgt"/><path class="llc6mabsz"/><circle class="ojea60bmv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:goat" /></template>
