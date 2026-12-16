<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jdsuk_j5t.css';
import '../../css/y/y8kvqfb9b.css';
import '../../css/j/jsje_sbux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jdsuk_j5t wm-a"/><path class="wm-k y8kvqfb9b"/><path class="jsje_sbux wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ladybug-sketch" /></template>
