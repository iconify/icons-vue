<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yisit52_x.css';
import '../../css/x/x26a8iq1c.css';
import '../../css/s/sxdqr3bbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yisit52_x"/><path class="x26a8iq1c"/><path class="sxdqr3bbx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-horizontal" /></template>
