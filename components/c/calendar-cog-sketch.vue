<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zffbq5bgd.css';
import '../../css/h/h1wv8ibzq.css';
import '../../css/v/vimdwrbtz.css';
import '../../css/u/ugweh01dp.css';
import '../../css/u/ul437lbcf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="zffbq5bgd"/><path class="h1wv8ibzq wm-k"/><path class="vimdwrbtz wm-a"/><path class="ugweh01dp wm-k"/><path class="ul437lbcf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-cog-sketch" /></template>
