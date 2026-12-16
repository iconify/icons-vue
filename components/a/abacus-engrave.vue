<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p6isur2td.css';
import '../../css/p/porhd0bpb.css';
import '../../css/i/i4gr2t_9b.css';
import '../../css/z/zawbi9b4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p6isur2td"/><path class="porhd0bpb wm-shadow"/><path class="i4gr2t_9b"/><path class="zawbi9b4u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:abacus-engrave" /></template>
