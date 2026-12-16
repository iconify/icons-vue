<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/gj8it0fes.css';
import '../../css/c/cl_cy06fy.css';
import '../../css/a/auvrotblp.css';
import '../../css/t/tngys8bkw.css';
import '../../css/h/h7cuw7b-e.css';
import '../../css/e/etzsf63ku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="gj8it0fes wm-k"/><path class="cl_cy06fy wm-shadow"/><path class="auvrotblp wm-k"/><path class="tngys8bkw wm-k"/><path class="h7cuw7b-e wm-k"/><path class="etzsf63ku wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rakhi-engrave" /></template>
