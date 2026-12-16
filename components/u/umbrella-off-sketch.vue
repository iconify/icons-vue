<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/dlw0fnb4x.css';
import '../../css/b/b34z2aczo.css';
import '../../css/k/k4ti80b5n.css';
import '../../css/p/ph_ne0c4m.css';
import '../../css/r/r1bqctfnc.css';
import '../../css/s/si4a5hsux.css';
import '../../css/w/wsfnsw3kv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="dlw0fnb4x"/><path class="b34z2aczo wm-k"/><path class="k4ti80b5n wm-a"/><path class="ph_ne0c4m wm-s"/><path class="r1bqctfnc wm-k"/><path class="si4a5hsux wm-a"/><path class="wm-s wsfnsw3kv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:umbrella-off-sketch" /></template>
