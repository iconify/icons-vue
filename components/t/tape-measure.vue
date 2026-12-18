<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ktny-ozoh.css';
import '../../css/e/e8rogbysh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ktny-ozoh"/><circle class="e8rogbysh"/><line x1="17" x2="21" y1="18.5" y2="18.5"/><line x1="21" x2="21" y1="16" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tape-measure" /></template>
