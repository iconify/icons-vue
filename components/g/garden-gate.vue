<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lzn3f_pzn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lzn3f_pzn"/><line x1="7.75" x2="16.25" y1="13.25" y2="13.25"/><line x1="7.75" x2="16.25" y1="18" y2="18"/><line x1="7.75" x2="7.75" y1="11.5" y2="20.5"/><line x1="12" x2="12" y1="11.5" y2="20.5"/><line x1="16.25" x2="16.25" y1="11.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:garden-gate" /></template>
