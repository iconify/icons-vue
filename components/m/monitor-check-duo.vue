<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tu0-m0rqe.css';
import '../../css/w/w_1wfmbxq.css';
import '../../css/c/csac9jvtl.css';
import '../../css/v/vxuqhab0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tu0-m0rqe"/><path class="w_1wfmbxq wm-s"/><path class="csac9jvtl"/><path class="vxuqhab0r wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-check-duo" /></template>
