<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rc2o6w0vh.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uk0pygcnb.css';
import '../../css/y/ytcpg9bjq.css';
import '../../css/l/lqlgqksyh.css';
import '../../css/k/k6kg7ms6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rc2o6w0vh secondary"/><g class="dt0cm9dhy primary"><path class="uk0pygcnb"/><path class="ytcpg9bjq"/><path class="lqlgqksyh"/><path class="k6kg7ms6j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:semi-trailer-duo" /></template>
