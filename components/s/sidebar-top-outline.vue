<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i3qigib_v.css';
import '../../css/l/lsbyrbcyh.css';
import '../../css/x/xvmsayuoz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i3qigib_v"/><path class="lsbyrbcyh"/><path class="xvmsayuoz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-top-outline" /></template>
