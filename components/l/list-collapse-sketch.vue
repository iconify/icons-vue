<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kqux5sbjm.css';
import '../../css/q/qlmb1_b3i.css';
import '../../css/e/e_x9r9biz.css';
import '../../css/r/rt9c6cczs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kqux5sbjm wm-k"/><path class="qlmb1_b3i wm-a"/><path class="e_x9r9biz wm-k"/><path class="rt9c6cczs wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-collapse-sketch" /></template>
