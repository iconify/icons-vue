<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s4o55qbyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s4o55qbyp"/><line x1="3.5" x2="7.5" y1="6" y2="6"/><line x1="3.5" x2="20.5" y1="16" y2="16"/><line x1="3.5" x2="14" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:annotate" /></template>
