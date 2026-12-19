<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cgcbw4b4n.css';
import '../../css/o/o3lghfbas.css';
import '../../css/b/bqxdj6bhi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cgcbw4b4n"/><path class="o3lghfbas"/><path class="bqxdj6bhi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:watch-bold" /></template>
