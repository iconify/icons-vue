<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cv_5gikkt.css';
import '../../css/h/hlu85ipeu.css';
import '../../css/q/qyntkabje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cv_5gikkt"/><path class="hlu85ipeu"/><path class="qyntkabje"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:timer-2-bulk" /></template>
