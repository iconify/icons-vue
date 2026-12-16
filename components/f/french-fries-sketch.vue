<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/n0ft12fox.css';
import '../../css/w/wx_9dmb8m.css';
import '../../css/j/jhvkl8bxx.css';
import '../../css/e/ev7qf8-dj.css';
import '../../css/f/f714f-h4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="n0ft12fox"/><path class="wm-k wx_9dmb8m"/><path class="jhvkl8bxx wm-a"/><path class="ev7qf8-dj wm-k"/><path class="f714f-h4v wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:french-fries-sketch" /></template>
