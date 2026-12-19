<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bkpt4hpwu.css';
import '../../css/t/tgvrnfofm.css';
import '../../css/x/xrg18ccqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bkpt4hpwu"/><path class="tgvrnfofm"/><path class="xrg18ccqn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:vuesax-outline" /></template>
