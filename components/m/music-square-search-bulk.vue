<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cau8fcbbk.css';
import '../../css/c/crk_gxa3y.css';
import '../../css/a/acouy0-xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cau8fcbbk"/><path class="crk_gxa3y"/><path class="acouy0-xs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:music-square-search-bulk" /></template>
