<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/ag4w02_mv.css';
import '../../css/o/og1zlvtrn.css';
import '../../css/b/bh60y9b8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ag4w02_mv"/><path class="og1zlvtrn"/><path class="bh60y9b8n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:boxes" /></template>
