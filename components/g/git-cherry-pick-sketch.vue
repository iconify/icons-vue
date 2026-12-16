<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vs1xbdcqo.css';
import '../../css/e/e3f0qvbfo.css';
import '../../css/k/kt2fp5pts.css';
import '../../css/n/n2jnn5bhl.css';
import '../../css/u/u-e389rqa.css';
import '../../css/l/l-jj0lb2o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vs1xbdcqo"/><path class="e3f0qvbfo wm-k"/><path class="kt2fp5pts wm-s"/><path class="n2jnn5bhl wm-k"/><path class="u-e389rqa wm-a"/><path class="l-jj0lb2o wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:git-cherry-pick-sketch" /></template>
