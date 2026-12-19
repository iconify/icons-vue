<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/b/bfqbrum8b.css';
import '../../css/g/gah7yd2ig.css';
import '../../css/b/bbvy17bhv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="bfqbrum8b"/><path class="gah7yd2ig"/><path class="bbvy17bhv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:flag-broken" /></template>
