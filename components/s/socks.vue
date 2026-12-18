<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/do2q2nahy.css';
import '../../css/t/t2r0b55bv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="do2q2nahy"/><line x1="7" x2="14" y1="6.5" y2="6.5"/><path class="t2r0b55bv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:socks" /></template>
