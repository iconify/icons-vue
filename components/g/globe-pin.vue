<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z_0q1g2an.css';
import '../../css/x/xnlxzbcop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z_0q1g2an"/><line x1="5" x2="19" y1="10" y2="10"/><path class="xnlxzbcop"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:globe-pin" /></template>
