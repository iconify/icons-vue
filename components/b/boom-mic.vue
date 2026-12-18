<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/elfcqpd2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="elfcqpd2e"/><line x1="11" x2="11" y1="3" y2="8.5"/><line x1="15" x2="15" y1="8.5" y2="11"/><line x1="15" x2="4" y1="11" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:boom-mic" /></template>
