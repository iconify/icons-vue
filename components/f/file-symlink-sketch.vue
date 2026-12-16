<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/asliqabah.css';
import '../../css/m/m9wvwqbcr.css';
import '../../css/p/pdsuge-bm.css';
import '../../css/m/m4s_lmbjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="asliqabah"/><path class="m9wvwqbcr wm-a"/><path class="pdsuge-bm wm-k"/><path class="m4s_lmbjt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-symlink-sketch" /></template>
