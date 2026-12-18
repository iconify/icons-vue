<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q7pna5tqj.css';
import '../../css/i/ifq16q3rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q7pna5tqj"/><line x1="3.5" x2="20.5" y1="12.5" y2="12.5"/><path class="ifq16q3rl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:range-hood" /></template>
