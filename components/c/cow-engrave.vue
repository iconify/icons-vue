<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/odoanjnnv.css';
import '../../css/r/re0nqtmgs.css';
import '../../css/t/tgu6v5biq.css';
import '../../css/f/fmkirgbjd.css';
import '../../css/r/re7owikkk.css';
import '../../css/q/qk31hgi4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="odoanjnnv wm-k"/><path class="re0nqtmgs wm-a"/><path class="tgu6v5biq wm-shadow"/><path class="fmkirgbjd wm-k"/><path class="re7owikkk wm-k"/><path class="qk31hgi4u wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cow-engrave" /></template>
