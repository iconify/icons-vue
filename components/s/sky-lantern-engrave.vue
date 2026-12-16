<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i8nirebvx.css';
import '../../css/p/p765mccof.css';
import '../../css/d/dziozx41z.css';
import '../../css/p/p036lacck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i8nirebvx wm-k"/><path class="p765mccof wm-shadow"/><path class="dziozx41z wm-k"/><path class="p036lacck wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sky-lantern-engrave" /></template>
