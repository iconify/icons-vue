<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/aczot2bqm.css';
import '../../css/x/xedd22b0o.css';
import '../../css/y/y_jfvcwtp.css';
import '../../css/l/l484bmbsu.css';
import '../../css/t/th9km1b0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="aczot2bqm wm-k"/><path class="wm-a xedd22b0o"/><path class="wm-shadow y_jfvcwtp"/><path class="l484bmbsu wm-k"/><path class="th9km1b0i wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-closed-engrave" /></template>
