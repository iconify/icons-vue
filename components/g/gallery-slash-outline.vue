<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f9jbmvbcm.css';
import '../../css/p/p1irntr6i.css';
import '../../css/p/pkku2xvxu.css';
import '../../css/u/u1qaq-bxq.css';
import '../../css/i/i5m_hfb1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f9jbmvbcm"/><path class="p1irntr6i"/><path class="pkku2xvxu"/><path class="u1qaq-bxq"/><path class="i5m_hfb1u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-slash-outline" /></template>
