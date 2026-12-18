<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xq7618zmg.css';
import '../../css/s/sjirm9bdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="9.5" x2="14.5" y1="3" y2="3"/><line x1="12" x2="12" y1="3" y2="6.5"/><path class="xq7618zmg"/><line x1="3" x2="21" y1="10" y2="10"/><path class="sjirm9bdj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ceiling-fan" /></template>
