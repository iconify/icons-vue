<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ip6jzppgi.css';
import '../../css/z/zvw1vie2k.css';
import '../../css/o/o-7z-tbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ip6jzppgi"/><path class="zvw1vie2k"/><path class="o-7z-tbda"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tree-outline" /></template>
