<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sqx-k1-9k.css';
import '../../css/m/mvvsf8bzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="19.5" y1="12" y2="12"/><line x1="12" x2="12" y1="3" y2="8"/><path class="sqx-k1-9k"/><line x1="12" x2="12" y1="21" y2="16"/><path class="mvvsf8bzf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-collapse-vertical" /></template>
