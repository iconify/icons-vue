<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yw227t0mb.css';
import '../../css/w/wd-bv-4yv.css';
import '../../css/g/g9c4ykb9u.css';
import '../../css/n/n6em9757o.css';
import '../../css/r/rb2y4xbps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yw227t0mb"/><path class="wd-bv-4yv"/><path class="g9c4ykb9u"/><path class="n6em9757o"/><path class="rb2y4xbps"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-up-wide-narrow" /></template>
