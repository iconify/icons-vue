<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yxzsskyhm.css';
import '../../css/b/bg-m6fblu.css';
import '../../css/m/m1lwi_beh.css';
import '../../css/p/p2wyskyny.css';
import '../../css/y/y00fqxbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k yxzsskyhm"/><path class="bg-m6fblu wm-a"/><path class="m1lwi_beh wm-shadow"/><path class="p2wyskyny wm-k"/><path class="wm-a y00fqxbnk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:dolphin-engrave" /></template>
