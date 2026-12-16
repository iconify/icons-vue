<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fiiiof4bl.css';
import '../../css/t/tbkk5gbrh.css';
import '../../css/x/xprxscc4w.css';
import '../../css/q/qdrhb6bah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fiiiof4bl wm-k"/><path class="tbkk5gbrh wm-a"/><path class="wm-k xprxscc4w"/><path class="qdrhb6bah wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-start-sketch" /></template>
