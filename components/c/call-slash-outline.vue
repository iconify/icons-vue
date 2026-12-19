<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m-vzo2bzt.css';
import '../../css/s/s-tg_912v.css';
import '../../css/u/u7w4hybiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m-vzo2bzt"/><path class="s-tg_912v"/><path class="u7w4hybiw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-slash-outline" /></template>
