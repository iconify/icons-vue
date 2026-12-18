<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="4" y2="20"/><line x1="18.93" x2="5.07" y1="8" y2="16"/><line x1="18.93" x2="5.07" y1="16" y2="8"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:asterisk" /></template>
