<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mu8hmcbgw.css';
import '../../css/l/lr2r-y2zt.css';
import '../../css/b/bo9u0zvxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mu8hmcbgw"/><path class="lr2r-y2zt"/><path class="bo9u0zvxo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:location-slash-bulk" /></template>
