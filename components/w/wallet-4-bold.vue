<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cwxvntbmd.css';
import '../../css/c/ckgyrccsq.css';
import '../../css/o/oh07w2taq.css';
import '../../css/h/hipk9ib2p.css';
import '../../css/y/yuko1ticp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cwxvntbmd"/><path class="ckgyrccsq"/><path class="oh07w2taq"/><path class="hipk9ib2p"/><path class="yuko1ticp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-4-bold" /></template>
