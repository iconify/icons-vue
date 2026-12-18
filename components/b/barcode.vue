<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="4.5" y1="4" y2="20"/><line x1="9.5" x2="9.5" y1="4" y2="15.5"/><line x1="14.5" x2="14.5" y1="4" y2="15.5"/><line x1="19.5" x2="19.5" y1="4" y2="20"/><line x1="8" x2="16" y1="19.75" y2="19.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barcode" /></template>
