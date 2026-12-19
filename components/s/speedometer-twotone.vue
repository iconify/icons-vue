<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/psxollhmi.css';
import '../../css/m/mhd7egbrb.css';
import '../../css/a/a-e7nm5ri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="psxollhmi"/><path class="mhd7egbrb"/><path class="a-e7nm5ri"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speedometer-twotone" /></template>
