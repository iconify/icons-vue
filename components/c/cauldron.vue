<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/afspe5rkf.css';
import '../../css/q/q2-ugu5rd.css';
import '../../css/b/bm9i9kbrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="afspe5rkf"/><circle class="q2-ugu5rd wm-s"/><circle class="bm9i9kbrv wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cauldron" /></template>
