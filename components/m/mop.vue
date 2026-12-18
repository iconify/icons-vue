<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h1p4bpbqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="18.88" x2="13.5" y1="2.92" y2="12.23"/><path class="h1p4bpbqm"/><line x1="12.25" x2="10.63" y1="14.4" y2="17.21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mop" /></template>
