<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/oxbaltmyk.css';
import '../../css/c/ceamzemmv.css';
import '../../css/g/g2b3t_bnb.css';
import '../../css/p/px0l6g9ht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="oxbaltmyk wm-k"/><path class="ceamzemmv wm-a"/><path class="g2b3t_bnb wm-k"/><path class="px0l6g9ht wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shrimp-sketch" /></template>
