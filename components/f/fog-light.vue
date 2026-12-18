<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fyq3bsb0x.css';
import '../../css/z/z0j07tbnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fyq3bsb0x"/><line x1="10.5" x2="3.5" y1="7" y2="8.5"/><line x1="10.5" x2="3.5" y1="11.25" y2="12.75"/><line x1="10.5" x2="3.5" y1="15.5" y2="17"/><path class="z0j07tbnz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fog-light" /></template>
