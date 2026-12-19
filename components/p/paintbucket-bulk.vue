<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zaqzt_mgd.css';
import '../../css/o/ogvm2zbgs.css';
import '../../css/d/dwrhg-b5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zaqzt_mgd"/><path class="ogvm2zbgs"/><path class="dwrhg-b5z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:paintbucket-bulk" /></template>
