<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bpu1ajfgl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bpu1ajfgl"/><line x1="14" x2="14" y1="11.25" y2="15.5"/><line x1="14" x2="14" y1="18.5" y2="21"/><line x1="11.5" x2="16.5" y1="21" y2="21"/><line x1="12" x2="16" y1="11.25" y2="11.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clamp" /></template>
