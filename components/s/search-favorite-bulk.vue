<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jofl22bsk.css';
import '../../css/i/ie9b6qz7s.css';
import '../../css/j/jud_pkbyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jofl22bsk"/><path class="ie9b6qz7s"/><path class="jud_pkbyg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-favorite-bulk" /></template>
