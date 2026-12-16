<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ivy-8g9at.css';
import '../../css/p/p57z8gpvv.css';
import '../../css/j/jf3ff5b6w.css';
import '../../css/g/gi_p70b2p.css';
import '../../css/y/ylilxtb4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ivy-8g9at wm-k"/><path class="p57z8gpvv wm-a"/><path class="jf3ff5b6w wm-shadow"/><path class="gi_p70b2p wm-k"/><path class="wm-a ylilxtb4t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:move-diagonal-engrave" /></template>
