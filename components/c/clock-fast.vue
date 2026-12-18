<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z8f5c5hav.css';
import '../../css/a/a2nb8zv1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z8f5c5hav"/><path class="a2nb8zv1h"/><line x1="4" x2="8" y1="8.5" y2="8.5"/><line x1="2.75" x2="7" y1="12" y2="12"/><line x1="4" x2="8" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clock-fast" /></template>
