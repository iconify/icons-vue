<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l6g_bpbss.css';
import '../../css/r/rdrr-lb6b.css';
import '../../css/l/lq_i5tsle.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l6g_bpbss"/><circle class="rdrr-lb6b"/><path class="lq_i5tsle"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cherry-blossom" /></template>
