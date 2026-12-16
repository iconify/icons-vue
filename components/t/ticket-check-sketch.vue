<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/nr63slb4c.css';
import '../../css/l/lmrjkfuqd.css';
import '../../css/i/inzi8q0uu.css';
import '../../css/z/zk-kbvbkd.css';
import '../../css/n/nba869hdl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="nr63slb4c"/><path class="lmrjkfuqd wm-k"/><path class="inzi8q0uu wm-s"/><path class="wm-k zk-kbvbkd"/><path class="nba869hdl wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ticket-check-sketch" /></template>
