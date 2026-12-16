<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c3k32-waj.css';
import '../../css/g/g8i6o_bir.css';
import '../../css/q/qata3ccnq.css';
import '../../css/p/pl6uhm4xz.css';
import '../../css/n/nprzhbu1m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c3k32-waj wm-k"/><path class="g8i6o_bir wm-k"/><path class="qata3ccnq wm-k"/><path class="pl6uhm4xz wm-k"/><path class="nprzhbu1m wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avatar-dino-sketch" /></template>
