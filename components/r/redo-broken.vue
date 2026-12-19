<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/th7l4qbfv.css';
import '../../css/f/f1my25bwx.css';
import '../../css/b/biv86gb5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="th7l4qbfv"/><path class="f1my25bwx"/><path class="biv86gb5b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:redo-broken" /></template>
