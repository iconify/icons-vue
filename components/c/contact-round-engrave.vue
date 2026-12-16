<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tz8wsfqbh.css';
import '../../css/z/zu1v_n2ra.css';
import '../../css/t/t60ip0bmf.css';
import '../../css/m/mbcrzs1oh.css';
import '../../css/h/hbl7pjx8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tz8wsfqbh wm-k"/><path class="wm-a zu1v_n2ra"/><path class="t60ip0bmf wm-shadow"/><path class="mbcrzs1oh wm-k"/><path class="hbl7pjx8z wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:contact-round-engrave" /></template>
