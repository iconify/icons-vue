<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hnrkcmc5f.css';
import '../../css/s/sbc391b3t.css';
import '../../css/r/rmw7b2b5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hnrkcmc5f"/><path class="sbc391b3t"/><path class="rmw7b2b5c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-outline" /></template>
