<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ea1h9aceb.css';
import '../../css/b/bibmo2aph.css';
import '../../css/s/sepl_4bct.css';
import '../../css/a/aebdvsb1k.css';
import '../../css/t/tm_swsbqu.css';
import '../../css/r/rgve52bxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ea1h9aceb wm-k"/><path class="bibmo2aph wm-a"/><path class="sepl_4bct wm-shadow"/><path class="aebdvsb1k wm-k"/><path class="tm_swsbqu wm-k"/><path class="rgve52bxs wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tractor-engrave" /></template>
