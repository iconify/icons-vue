<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k4-5wf0ar.css';
import '../../css/e/egw225boj.css';
import '../../css/f/fc3j9nayz.css';
import '../../css/z/z2v1xkb_y.css';
import '../../css/x/xl856hbpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k4-5wf0ar"/><path class="egw225boj wm-k"/><path class="fc3j9nayz wm-a"/><path class="wm-k z2v1xkb_y"/><path class="wm-a xl856hbpi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-input-sketch" /></template>
