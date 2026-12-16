<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ysw1mtbao.css';
import '../../css/a/abcpc2f-y.css';
import '../../css/w/w95k5cbmr.css';
import '../../css/i/impmg7bdv.css';
import '../../css/u/un_7lobto.css';
import '../../css/z/zeymg9b_w.css';
import '../../css/p/pi24rxbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-shadow ysw1mtbao"/><path class="abcpc2f-y wm-k"/><path class="w95k5cbmr wm-k"/><path class="impmg7bdv wm-k"/><path class="un_7lobto wm-k"/><path class="wm-k zeymg9b_w"/><path class="pi24rxbae wm-shine"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-pastel:redo-2" /></template>
