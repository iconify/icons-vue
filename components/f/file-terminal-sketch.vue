<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jj__u6b0y.css';
import '../../css/y/ybiv_zbbr.css';
import '../../css/s/s41078bvt.css';
import '../../css/h/hfq5-4bcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jj__u6b0y"/><path class="wm-a ybiv_zbbr"/><path class="s41078bvt wm-k"/><path class="hfq5-4bcc wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-terminal-sketch" /></template>
