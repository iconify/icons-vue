<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/m29naxr8k.css';
import '../../css/u/umlmvc14u.css';
import '../../css/n/nljdzrb2k.css';
import '../../css/b/b9shslc2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="m29naxr8k wm-k"/><path class="umlmvc14u wm-a"/><path class="nljdzrb2k wm-k"/><path class="b9shslc2h wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:blinds-sketch" /></template>
