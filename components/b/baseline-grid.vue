<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e565rlbvm.css';
import '../../css/q/q3ts71lfg.css';
import '../../css/e/ejvkzdbyf.css';
import '../../css/b/b-_cot4up.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="10.5" y2="10.5"/><line x1="3" x2="21" y1="20" y2="20"/><path class="e565rlbvm"/><circle class="q3ts71lfg"/><line x1="17.5" x2="17.5" y1="6" y2="10.5"/><path class="ejvkzdbyf"/><circle class="b-_cot4up"/><line x1="17.5" x2="17.5" y1="15.5" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:baseline-grid" /></template>
