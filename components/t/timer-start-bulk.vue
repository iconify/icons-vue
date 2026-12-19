<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hlu85ipeu.css';
import '../../css/q/qyntkabje.css';
import '../../css/s/sh05ysb6m.css';
import '../../css/c/cz44gmbhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hlu85ipeu"/><path class="qyntkabje"/><path class="sh05ysb6m"/><path class="cz44gmbhw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:timer-start-bulk" /></template>
