<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="4" y1="6.5" y2="9.5"/><line x1="8" x2="8" y1="4.5" y2="11.5"/><line x1="12" x2="12" y1="6" y2="10"/><line x1="16" x2="16" y1="4" y2="12"/><line x1="20" x2="20" y1="6.5" y2="9.5"/><line x1="4" x2="20" y1="16" y2="16"/><line x1="4" x2="14" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:transcription" /></template>
