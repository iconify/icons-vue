<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iwyxde83g.css';
import '../../css/s/s_t80nbdk.css';
import '../../css/k/kujjlebrj.css';
import '../../css/l/ltuo5ubdi.css';
import '../../css/a/avyg8693c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iwyxde83g"/><path class="s_t80nbdk wm-k"/><path class="kujjlebrj wm-a"/><path class="ltuo5ubdi wm-k"/><path class="avyg8693c wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:flower-2-sketch" /></template>
