<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mnwd-aboc.css';
import '../../css/a/ab8p1kbwf.css';
import '../../css/v/vo9yz4blb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mnwd-aboc wm-k"/><path class="ab8p1kbwf wm-k"/><path class="vo9yz4blb wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bluetooth-connected-sketch" /></template>
