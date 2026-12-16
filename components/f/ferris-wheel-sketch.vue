<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zoxng4cqb.css';
import '../../css/a/a2r8_9bpn.css';
import '../../css/j/jl18aac2u.css';
import '../../css/b/bgxt_3yyh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="zoxng4cqb"/><path class="a2r8_9bpn wm-k"/><path class="jl18aac2u wm-k"/><path class="bgxt_3yyh wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ferris-wheel-sketch" /></template>
