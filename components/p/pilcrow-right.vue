<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cmb7dmbhv.css';
import '../../css/l/lzwfq14fm.css';
import '../../css/o/olqp5-9mh.css';
import '../../css/y/yu4xm_znn.css';
import '../../css/q/q7afd3b7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cmb7dmbhv"/><path class="lzwfq14fm"/><path class="olqp5-9mh"/><path class="yu4xm_znn"/><path class="q7afd3b7j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pilcrow-right" /></template>
