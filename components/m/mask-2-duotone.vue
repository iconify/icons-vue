<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kcrcm09tn.css';
import '../../css/k/k8xvb2b1x.css';
import '../../css/o/oy1ngbcox.css';
import '../../css/a/ah2in0bfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kcrcm09tn"/><path class="k8xvb2b1x"/></g><path class="oy1ngbcox"/><path class="ah2in0bfy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mask-2-duotone" /></template>
