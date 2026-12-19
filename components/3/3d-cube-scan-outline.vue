<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/s6crag3mj.css';
import '../../css/r/r4t5wml5h.css';
import '../../css/e/epk9iwbpa.css';
import '../../css/c/csfi96wof.css';
import '../../css/i/i75jpvqad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s6crag3mj"/><path class="r4t5wml5h"/><path class="epk9iwbpa"/><path class="csfi96wof"/><path class="i75jpvqad"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3d-cube-scan-outline" /></template>
