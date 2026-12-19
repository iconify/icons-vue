<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/r/rkken_pys.css';
import '../../css/b/bio_dgb5w.css';
import '../../css/b/ba9th1brk.css';
import '../../css/d/dje4ht_yz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="rkken_pys"/><path class="bio_dgb5w"/></g><path class="ba9th1brk"/><path class="dje4ht_yz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:html-5-duotone" /></template>
