<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/di9nb-_8c.css';
import '../../css/t/toio1zudv.css';
import '../../css/h/h4882bkuh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="di9nb-_8c"/><path class="toio1zudv wm-shadow"/><path class="h4882bkuh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-helping-engrave" /></template>
