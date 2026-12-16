<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vdhc49bkd.css';
import '../../css/m/m58oaacem.css';
import '../../css/k/kj87kx65t.css';
import '../../css/q/qwsf1pb5k.css';
import '../../css/p/pgwne0bii.css';
import '../../css/g/g5nq5fb_k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vdhc49bkd wm-k"/><path class="m58oaacem wm-a"/><path class="kj87kx65t wm-shadow"/><path class="qwsf1pb5k wm-k"/><path class="pgwne0bii wm-k"/><path class="g5nq5fb_k wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:snake-engrave" /></template>
