<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xglklabzt.css';
import '../../css/n/n4cgbkbig.css';
import '../../css/x/xdy-4pivi.css';
import '../../css/u/up9bc5b1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="xglklabzt"/><path class="n4cgbkbig"/><line x1="11.5" x2="16" y1="8.5" y2="4.5"/><circle class="xdy-4pivi"/><path class="up9bc5b1r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eye-patch" /></template>
