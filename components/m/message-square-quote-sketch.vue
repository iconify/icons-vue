<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/r4kxpyg2m.css';
import '../../css/p/prenw4bid.css';
import '../../css/v/vdgrf1b3w.css';
import '../../css/r/r-su4acod.css';
import '../../css/o/ogrr8zblo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="r4kxpyg2m"/><path class="prenw4bid wm-k"/><path class="vdgrf1b3w wm-a"/><path class="r-su4acod wm-k"/><path class="ogrr8zblo wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:message-square-quote-sketch" /></template>
