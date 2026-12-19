<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bszyaqbql.css';
import '../../css/g/g4a6b99qr.css';
import '../../css/i/ix1xnybrr.css';
import '../../css/e/ew6244cld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bszyaqbql"/><path class="g4a6b99qr"/><path class="ix1xnybrr"/><path class="ew6244cld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:path-square-outline" /></template>
