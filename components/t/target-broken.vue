<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/nhtk03brt.css';
import '../../css/d/dtokaqfhl.css';
import '../../css/d/det241qwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path pathLength="100" class="nhtk03brt"/><path class="dtokaqfhl"/><path class="det241qwk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:target-broken" /></template>
