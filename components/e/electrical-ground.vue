<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="3" y2="11"/><line x1="4.5" x2="19.5" y1="11" y2="11"/><line x1="7.5" x2="16.5" y1="15" y2="15"/><line x1="10.5" x2="13.5" y1="19" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:electrical-ground" /></template>
