<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/r5a71fbnd.css';
import '../../css/f/flf5zqbrj.css';
import '../../css/w/wwvdl-h_f.css';
import '../../css/h/h-xt0z5nn.css';
import '../../css/g/gbxhy2htb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="r5a71fbnd wm-k"/><path class="flf5zqbrj wm-shadow"/><path class="wm-k wwvdl-h_f"/><path class="h-xt0z5nn wm-a"/><path class="gbxhy2htb wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:watermelon-engrave" /></template>
