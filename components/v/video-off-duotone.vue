<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xwt83kg1x.css';
import '../../css/l/lhvzw3bre.css';
import '../../css/g/gb680j7bo.css';
import '../../css/s/sxs-rfblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xwt83kg1x"/><path class="lhvzw3bre"/><path class="gb680j7bo"/><path class="sxs-rfblv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:video-off-duotone" /></template>
