<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/izpfmh1uv.css';
import '../../css/r/r5xshmk3d.css';
import '../../css/w/w79q6q1tl.css';
import '../../css/b/baji9pdkw.css';
import '../../css/i/iegcnjb3p.css';
import '../../css/p/pk1ekjvnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="izpfmh1uv"/><path class="r5xshmk3d"/><path class="w79q6q1tl"/><path class="baji9pdkw"/><path class="iegcnjb3p"/><path class="pk1ekjvnl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-horizontal-distribute-end-filled" /></template>
