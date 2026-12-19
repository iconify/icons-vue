<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hezi9-12d.css';
import '../../css/n/ntdm4okxz.css';
import '../../css/u/uzpwp6bvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hezi9-12d"/><path class="ntdm4okxz"/><path class="uzpwp6bvn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-charge-outline" /></template>
