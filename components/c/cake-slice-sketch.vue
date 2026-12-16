<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/ynuwxc8ji.css';
import '../../css/j/j45dgmk_w.css';
import '../../css/f/fb9vmmbjs.css';
import '../../css/l/l50ixdlhy.css';
import '../../css/t/tcm0u8bps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ynuwxc8ji"/><path class="j45dgmk_w wm-k"/><path class="fb9vmmbjs wm-a"/><path class="l50ixdlhy wm-k"/><path class="tcm0u8bps wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cake-slice-sketch" /></template>
