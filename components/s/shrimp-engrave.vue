<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p3mcl-b7b.css';
import '../../css/k/ky_0gqs4f.css';
import '../../css/w/wdpkyhbra.css';
import '../../css/j/jg-x6nq4o.css';
import '../../css/c/cqahlpbsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p3mcl-b7b"/><path class="ky_0gqs4f wm-shadow"/><path class="wdpkyhbra"/><path class="jg-x6nq4o"/><path class="cqahlpbsz wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shrimp-engrave" /></template>
