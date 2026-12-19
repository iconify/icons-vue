<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mrrplrsnq.css';
import '../../css/f/fl6e9jbjc.css';
import '../../css/a/agbujlbhd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mrrplrsnq"/><path class="fl6e9jbjc"/><path class="agbujlbhd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forward-5-seconds-outline" /></template>
