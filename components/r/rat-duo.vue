<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nqcaf8b5d.css';
import '../../css/u/uilc4p1oz.css';
import '../../css/o/ojpgcxxfg.css';
import '../../css/w/wmg-tacny.css';
import '../../css/t/temlpym5d.css';
import '../../css/b/bvkt-b4hf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nqcaf8b5d"/><path class="uilc4p1oz wm-a"/><path class="ojpgcxxfg"/><path class="wm-a wmg-tacny"/><path class="temlpym5d"/><path class="bvkt-b4hf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rat-duo" /></template>
