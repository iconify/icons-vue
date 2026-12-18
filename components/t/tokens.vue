<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ncl-tcckk.css';
import '../../css/s/sal06itsk.css';
import '../../css/u/u6a2rvbov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ncl-tcckk"/><path class="sal06itsk"/><path class="u6a2rvbov"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:tokens" /></template>
