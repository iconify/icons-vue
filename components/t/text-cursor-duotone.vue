<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t12ac4bzp.css';
import '../../css/i/i2cjfob6h.css';
import '../../css/u/u429nn4qo.css';
import '../../css/i/iuzwh_5zx.css';
import '../../css/x/x5deybwmi.css';
import '../../css/x/xpuflsbrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t12ac4bzp"/><path class="i2cjfob6h"/><path class="u429nn4qo"/><path class="iuzwh_5zx"/><path class="x5deybwmi"/><path class="xpuflsbrh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:text-cursor-duotone" /></template>
