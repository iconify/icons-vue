<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/l/lprb4i1xr.css';
import '../../css/z/z_ttv8ldt.css';
import '../../css/l/lxsb7t2ga.css';
import '../../css/k/kvwwn7bqq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="lprb4i1xr"/><path class="z_ttv8ldt"/><path class="lxsb7t2ga"/><path class="kvwwn7bqq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:git-compare" /></template>
