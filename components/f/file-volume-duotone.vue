<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gxfut8bpr.css';
import '../../css/r/rwmabpb2v.css';
import '../../css/m/milvkg3cv.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/k/k1oyc_1rf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gxfut8bpr"/><path class="rwmabpb2v"/><path class="milvkg3cv"/><path class="boz1ay-3b"/><path class="k1oyc_1rf"/><path class="rwmabpb2v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-volume-duotone" /></template>
