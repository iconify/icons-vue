<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tj4ahacev.css';
import '../../css/w/w4tp09bko.css';
import '../../css/q/q5uxk04qw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tj4ahacev"/><path class="w4tp09bko"/><path class="q5uxk04qw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:terminal-bulk" /></template>
