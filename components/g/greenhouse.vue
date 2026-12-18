<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g7bhudd0t.css';
import '../../css/q/qv75p0gge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g7bhudd0t"/><line x1="8" x2="8" y1="3.94" y2="20.5"/><line x1="16" x2="16" y1="3.94" y2="20.5"/><line x1="3" x2="21" y1="12" y2="12"/><line x1="12" x2="12" y1="20.5" y2="16.5"/><path class="qv75p0gge"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:greenhouse" /></template>
