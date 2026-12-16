<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k6tczmkgt.css';
import '../../css/s/snd9s_sri.css';
import '../../css/t/tonxkub3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k6tczmkgt"/><path class="snd9s_sri"/><path class="tonxkub3i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-grab-sketch" /></template>
