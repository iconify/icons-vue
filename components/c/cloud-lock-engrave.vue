<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c6__uq4_p.css';
import '../../css/s/s5ds_p0qu.css';
import '../../css/u/uz94kybyo.css';
import '../../css/x/xv2ubnbql.css';
import '../../css/g/gnddulbum.css';
import '../../css/y/yz8id7znw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c6__uq4_p wm-k"/><path class="s5ds_p0qu wm-s"/><path class="uz94kybyo wm-shadow"/><path class="wm-k xv2ubnbql"/><path class="gnddulbum wm-a"/><path class="wm-s yz8id7znw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cloud-lock-engrave" /></template>
