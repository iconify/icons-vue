<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l03c8-bte.css';
import '../../css/v/vuhiijbuz.css';
import '../../css/s/slqayr0zi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l03c8-bte"/><path class="vuhiijbuz"/><path class="slqayr0zi"/><line x1="9.5" x2="14.5" y1="11" y2="13"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:blockchain" /></template>
