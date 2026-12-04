<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n55op_hzc.css';
import '../../css/r/raxry2s-d.css';
import '../../css/k/kko2tbc9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="n55op_hzc"/><path class="raxry2s-d"/><path class="kko2tbc9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:peertube-dark" /></template>
