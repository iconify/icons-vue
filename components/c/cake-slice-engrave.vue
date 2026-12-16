<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x2zw6vy5u.css';
import '../../css/h/h8d7o2bdt.css';
import '../../css/p/p-rztstjz.css';
import '../../css/j/jpwbj7bkq.css';
import '../../css/w/w9xrz5bdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k x2zw6vy5u"/><path class="h8d7o2bdt wm-a"/><path class="p-rztstjz wm-shadow"/><path class="jpwbj7bkq wm-k"/><path class="w9xrz5bdh wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cake-slice-engrave" /></template>
