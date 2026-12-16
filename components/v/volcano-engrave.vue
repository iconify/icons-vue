<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i94re1b_r.css';
import '../../css/h/hree0zbva.css';
import '../../css/d/dbtmb_b4f.css';
import '../../css/s/s3gtnacfn.css';
import '../../css/h/h2k70yp9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i94re1b_r wm-k"/><path class="hree0zbva wm-a"/><path class="dbtmb_b4f wm-shadow"/><path class="s3gtnacfn wm-k"/><path class="h2k70yp9k wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:volcano-engrave" /></template>
