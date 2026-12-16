<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cc46ypban.css';
import '../../css/x/xzvv5ocpg.css';
import '../../css/j/jrnfr_b0f.css';
import '../../css/q/q3rc1srvw.css';
import '../../css/s/sava3rbel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cc46ypban wm-k"/><path class="wm-s xzvv5ocpg"/><path class="jrnfr_b0f wm-shadow"/><path class="q3rc1srvw wm-k"/><path class="sava3rbel wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-pen-engrave" /></template>
