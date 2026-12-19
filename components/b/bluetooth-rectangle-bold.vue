<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mj1mlbc0x.css';
import '../../css/g/gpzbf5b3c.css';
import '../../css/b/bkuskabkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mj1mlbc0x"/><path class="gpzbf5b3c"/><path class="bkuskabkt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bluetooth-rectangle-bold" /></template>
