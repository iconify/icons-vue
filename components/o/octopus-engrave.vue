<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/unwb0bbtp.css';
import '../../css/d/dfu_5tbui.css';
import '../../css/m/mqm5_db4q.css';
import '../../css/r/rtw6a569e.css';
import '../../css/o/o6c6pob5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="unwb0bbtp"/><path class="dfu_5tbui wm-shadow"/><path class="mqm5_db4q"/><path class="rtw6a569e wm-a"/><path class="o6c6pob5t wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:octopus-engrave" /></template>
