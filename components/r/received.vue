<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/q/qysfrpbsr.css';
import '../../css/h/hs-r44b0c.css';
import '../../css/i/imfoshban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="qysfrpbsr"/><path class="hs-r44b0c"/><path class="imfoshban"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:received" /></template>
