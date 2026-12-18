<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i6gclobyd.css';
import '../../css/r/r7qv-iblx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i6gclobyd"/><line x1="7" x2="12" y1="7.5" y2="7.5"/><line x1="7" x2="12" y1="11" y2="11"/><line x1="7" x2="9.5" y1="14.5" y2="14.5"/><path class="r7qv-iblx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:blog" /></template>
