<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jht11ibcf.css';
import '../../css/x/xlx_jpb4s.css';
import '../../css/c/clxt4kbmm.css';
import '../../css/s/s46v0rc6b.css';
import '../../css/m/mcd7eccrc.css';
import '../../css/b/bk81tsrnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jht11ibcf wm-k"/><path class="wm-a xlx_jpb4s"/><path class="clxt4kbmm wm-shadow"/><path class="s46v0rc6b wm-k"/><path class="mcd7eccrc wm-a"/><path class="bk81tsrnd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kayak-engrave" /></template>
