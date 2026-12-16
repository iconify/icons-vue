<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jx5jg4b3l.css';
import '../../css/q/q3wk2ubrw.css';
import '../../css/a/au4rkab0t.css';
import '../../css/n/nl01ywhlp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jx5jg4b3l"/><path class="q3wk2ubrw wm-k"/><path class="au4rkab0t wm-k"/><path class="nl01ywhlp wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shield-ban-sketch" /></template>
