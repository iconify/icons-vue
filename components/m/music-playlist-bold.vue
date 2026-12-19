<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uny7bjb1m.css';
import '../../css/g/gskxdgb5q.css';
import '../../css/c/cdpxu3k1r.css';
import '../../css/r/rsljafb8t.css';
import '../../css/o/oxse27weh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uny7bjb1m"/><path class="gskxdgb5q"/><path class="cdpxu3k1r"/><path class="rsljafb8t"/><path class="oxse27weh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:music-playlist-bold" /></template>
