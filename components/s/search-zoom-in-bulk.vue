<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/eif0vcb7q.css';
import '../../css/o/o3n6khb7q.css';
import '../../css/j/jud_pkbyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="eif0vcb7q"/><path class="o3n6khb7q"/><path class="jud_pkbyg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-zoom-in-bulk" /></template>
