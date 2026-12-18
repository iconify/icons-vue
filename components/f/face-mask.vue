<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d5cpz1brv.css';
import '../../css/l/l9gqd0m2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d5cpz1brv"/><line x1="9" x2="15" y1="10.5" y2="10.5"/><line x1="9" x2="15" y1="13.5" y2="13.5"/><path class="l9gqd0m2n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:face-mask" /></template>
