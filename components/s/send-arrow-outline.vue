<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/ghinm_brn.css';
import '../../css/s/s5yplwl1r.css';
import '../../css/o/o9qjlxrbk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ghinm_brn"/><path class="s5yplwl1r"/><path class="o9qjlxrbk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:send-arrow-outline" /></template>
