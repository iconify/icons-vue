<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/ln7ucxp_f.css';
import '../../css/w/wpw6db3th.css';
import '../../css/a/atk3e114q.css';
import '../../css/f/fbn_znb2g.css';
import '../../css/n/ns8nk_buc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ln7ucxp_f wm-a"/><path class="wm-k wpw6db3th"/><path class="atk3e114q wm-k"/><path class="fbn_znb2g wm-a"/><path class="ns8nk_buc wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shankh-sketch" /></template>
