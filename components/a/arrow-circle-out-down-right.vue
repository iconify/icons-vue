<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sxzyc6b6r.css';
import '../../css/r/rsecp4vvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sxzyc6b6r"/><line x1="10.5" x2="20" y1="10.5" y2="20"/><path class="rsecp4vvk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-circle-out-down-right" /></template>
