<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u9eyt3bxo.css';
import '../../css/y/yehhqybxp.css';
import '../../css/x/xvwqlpg7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u9eyt3bxo wm-a"/><path class="wm-k yehhqybxp"/><path class="wm-a xvwqlpg7x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-cycling-sketch" /></template>
