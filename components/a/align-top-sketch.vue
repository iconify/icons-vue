<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/soakkhhiz.css';
import '../../css/p/ph23azb1p.css';
import '../../css/s/sgk94fr4r.css';
import '../../css/u/u8zwk5bze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="soakkhhiz"/><path class="ph23azb1p wm-k"/><path class="sgk94fr4r wm-k"/><path class="u8zwk5bze wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:align-top-sketch" /></template>
