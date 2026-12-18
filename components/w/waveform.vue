<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="4" y1="10" y2="14"/><line x1="8" x2="8" y1="6" y2="18"/><line x1="12" x2="12" y1="3" y2="21"/><line x1="16" x2="16" y1="7.5" y2="16.5"/><line x1="20" x2="20" y1="10.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:waveform" /></template>
