<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/ckwgx03lv.css';
import '../../css/d/dn2om_bmr.css';
import '../../css/v/vcccjbbkf.css';
import '../../css/g/g1nd8zbcw.css';
import '../../css/g/g7a7subew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ckwgx03lv"/><path class="dn2om_bmr wm-k"/><path class="vcccjbbkf wm-a"/><path class="g1nd8zbcw wm-k"/><path class="g7a7subew wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:book-heart-sketch" /></template>
