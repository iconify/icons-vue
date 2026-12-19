<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zriji6bec.css';
import '../../css/c/c6lgnybeu.css';
import '../../css/i/ivkm_8bmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zriji6bec"/><path class="c6lgnybeu"/><path class="ivkm_8bmy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shuffle-bulk" /></template>
