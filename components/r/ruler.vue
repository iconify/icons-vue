<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jztldqbcs.css';
import '../../css/x/xw3zjbcnk.css';
import '../../css/k/kna5u_b5o.css';
import '../../css/k/kpb67hbwj.css';
import '../../css/w/w2gru2mfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jztldqbcs"/><path class="xw3zjbcnk"/><path class="kna5u_b5o"/><path class="kpb67hbwj"/><path class="w2gru2mfi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:ruler" /></template>
