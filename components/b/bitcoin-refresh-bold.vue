<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p3iumdb2f.css';
import '../../css/u/u1ddvoghd.css';
import '../../css/o/on_-lpbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p3iumdb2f"/><path class="u1ddvoghd"/><path class="on_-lpbrn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bitcoin-refresh-bold" /></template>
