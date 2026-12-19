<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w7yr7nbkq.css';
import '../../css/j/jvgmzwbgh.css';
import '../../css/v/vs5iqf7rg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w7yr7nbkq"/><path class="jvgmzwbgh"/><path class="vs5iqf7rg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-cloud-bold" /></template>
