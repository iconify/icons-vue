<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/sst8eybyh.css';
import '../../css/y/y36au9biz.css';
import '../../css/r/re1_3vb8n.css';
import '../../css/n/ntlk_kfse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="sst8eybyh"/><path class="wm-k y36au9biz"/><path class="re1_3vb8n wm-k"/><path class="ntlk_kfse wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-more-sketch" /></template>
