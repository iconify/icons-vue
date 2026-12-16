<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qp43g69gd.css';
import '../../css/w/wym2g7bgx.css';
import '../../css/l/lqiixburs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qp43g69gd"/><path class="wm-a wym2g7bgx"/><path class="lqiixburs wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hot-dog" /></template>
