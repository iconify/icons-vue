<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/ht7nx1vko.css';
import '../../css/q/qg17awxue.css';
import '../../css/h/h1l4cqbga.css';
import '../../css/l/lblusdbtd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ht7nx1vko"/><path class="qg17awxue wm-a"/><path class="h1l4cqbga wm-k"/><path class="lblusdbtd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:send-to-back-sketch" /></template>
