<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fp8k63d9z.css';
import '../../css/b/bmzkkebpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="9.5" x2="14.5" y1="3" y2="3"/><line x1="12" x2="12" y1="3" y2="12"/><path class="fp8k63d9z"/><line x1="4" x2="4" y1="11.5" y2="10"/><line x1="20" x2="20" y1="11.5" y2="10"/><line x1="8.25" x2="8.25" y1="15.75" y2="10"/><line x1="15.75" x2="15.75" y1="15.75" y2="10"/><path class="bmzkkebpa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chandelier" /></template>
