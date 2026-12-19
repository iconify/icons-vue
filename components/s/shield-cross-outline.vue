<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f7i3beb_b.css';
import '../../css/r/rri_qgbnb.css';
import '../../css/z/znimclqvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f7i3beb_b"/><path class="rri_qgbnb"/><path class="znimclqvh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-cross-outline" /></template>
