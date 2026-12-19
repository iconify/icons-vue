<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/htlcqubun.css';
import '../../css/q/qdv0kkhnd.css';
import '../../css/u/u7tq85bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="htlcqubun"/><path class="qdv0kkhnd"/><path class="u7tq85bnd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bluetooth-bold" /></template>
