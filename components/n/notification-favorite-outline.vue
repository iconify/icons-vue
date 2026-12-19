<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/irw5ehsqm.css';
import '../../css/g/g56bh1bhs.css';
import '../../css/j/j-okul59n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="irw5ehsqm"/><path class="g56bh1bhs"/><path class="j-okul59n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-favorite-outline" /></template>
