<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tksvyubxo.css';
import '../../css/u/ujjvotbak.css';
import '../../css/b/bwt9ecb2c.css';
import '../../css/m/m31b4hb_n.css';
import '../../css/b/br19b_b6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tksvyubxo"/><path class="ujjvotbak wm-shadow"/><path class="bwt9ecb2c"/><path class="m31b4hb_n"/><path class="br19b_b6m wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:squirrel-engrave" /></template>
