<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/ghn_kwwcv.css';
import '../../css/s/s__mjhbco.css';
import '../../css/j/j9mlgbcgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ghn_kwwcv"/><path class="s__mjhbco"/><path class="j9mlgbcgc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-2-bulk" /></template>
