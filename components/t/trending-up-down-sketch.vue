<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rhfja-bqw.css';
import '../../css/r/rvmfcfb7b.css';
import '../../css/q/qu3_ugb5r.css';
import '../../css/q/q9onlippt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rhfja-bqw wm-k"/><path class="rvmfcfb7b wm-a"/><path class="qu3_ugb5r wm-k"/><path class="q9onlippt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trending-up-down-sketch" /></template>
