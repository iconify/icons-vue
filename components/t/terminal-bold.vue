<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fng6irbns.css';
import '../../css/y/yqfyypb4i.css';
import '../../css/m/m1chjjb9u.css';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/io_zorbgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<mask id="SVGar7B1cOK" width="24" height="24" x="0" y="0" maskUnits="userSpaceOnUse"><rect class="fng6irbns"/><path class="yqfyypb4i"/><path class="m1chjjb9u"/></mask><g mask="url(#SVGar7B1cOK)" class="ft5dv1b6b"><path class="io_zorbgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:terminal-bold" /></template>
