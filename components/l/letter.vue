<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f4tay-_pu.css';
import '../../css/z/zehxkiwtg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="f4tay-_pu"/><path class="zehxkiwtg"/><line x1="9" x2="15" y1="6.5" y2="6.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:letter" /></template>
