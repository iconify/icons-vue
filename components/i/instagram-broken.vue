<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bns2rl3-g.css';
import '../../css/a/a9n-t_b2w.css';
import '../../css/i/i_twe4bxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bns2rl3-g"/><path class="a9n-t_b2w"/><path class="i_twe4bxo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:instagram-broken" /></template>
