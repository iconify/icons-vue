<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m023dnbyw.css';
import '../../css/k/kof2cac4b.css';
import '../../css/u/uqcne-bnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m023dnbyw"/><path class="kof2cac4b"/><path class="uqcne-bnt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3dcube-outline" /></template>
