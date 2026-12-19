<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u7u3kdoco.css';
import '../../css/u/uetgp1ezq.css';
import '../../css/c/c5y7y5btm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u7u3kdoco"/><path class="uetgp1ezq"/><path class="c5y7y5btm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-cross-bulk" /></template>
