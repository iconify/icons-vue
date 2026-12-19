<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xawk-dbzy.css';
import '../../css/h/h6cat9sod.css';
import '../../css/d/dkjkxe2as.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xawk-dbzy"/><path class="h6cat9sod"/><path class="dkjkxe2as"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-send-bulk" /></template>
