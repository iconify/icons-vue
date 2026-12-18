<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy28wzbkg.css';
import '../../css/g/gy_7s4bne.css';
import '../../css/j/j5fsbxtnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gy28wzbkg"/><rect class="gy_7s4bne"/><line x1="8.5" x2="8.5" y1="8.5" y2="13.5"/><line x1="6" x2="10.5" y1="16" y2="16"/><path class="j5fsbxtnb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smart-card" /></template>
