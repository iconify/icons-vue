<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/zfuma910l.css';
import '../../css/f/f1rjn5n9d.css';
import '../../css/o/of52wgbuj.css';
import '../../css/c/ck7l1rbex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zfuma910l"/><path class="f1rjn5n9d"/><path class="of52wgbuj"/><path class="ck7l1rbex"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-bar-increasing" /></template>
