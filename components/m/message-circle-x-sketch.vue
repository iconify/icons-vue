<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/ofcmq1vdb.css';
import '../../css/f/fs679dkos.css';
import '../../css/e/euyzdk8lw.css';
import '../../css/k/ktpazpbkm.css';
import '../../css/a/ap2sr4b3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ofcmq1vdb"/><path class="fs679dkos wm-k"/><path class="euyzdk8lw wm-a"/><path class="ktpazpbkm wm-k"/><path class="ap2sr4b3o wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-circle-x-sketch" /></template>
