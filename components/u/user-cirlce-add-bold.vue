<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yq1ce8b4e.css';
import '../../css/l/lmv3d36zl.css';
import '../../css/r/rc68mxb0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yq1ce8b4e"/><path class="lmv3d36zl"/><path class="rc68mxb0m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-cirlce-add-bold" /></template>
