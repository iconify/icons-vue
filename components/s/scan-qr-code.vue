<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/q/q92k4ubht.css';
import '../../css/t/tlrdaebgt.css';
import '../../css/a/ambwt0pbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="q92k4ubht wm-shadow"/><path class="tlrdaebgt wm-shadow"/><path class="ambwt0pbh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:scan-qr-code" /></template>
