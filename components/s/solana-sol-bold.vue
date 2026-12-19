<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gy9uc8bmc.css';
import '../../css/r/r9q0cdb2z.css';
import '../../css/e/e0u20ybde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gy9uc8bmc"/><path class="r9q0cdb2z"/><path class="e0u20ybde"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:solana-sol-bold" /></template>
