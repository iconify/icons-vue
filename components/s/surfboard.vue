<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_ns-ipts.css';
import '../../css/m/mk198rbys.css';
import '../../css/b/bnnnmxb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_ns-ipts wm-k"/><path class="mk198rbys wm-a"/><path class="bnnnmxb-h wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:surfboard" /></template>
