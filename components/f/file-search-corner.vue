<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u5wmu6hoi.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/k/kghw9cbfr.css';
import '../../css/m/mcd1xobeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u5wmu6hoi"/><path class="boz1ay-3b"/><path class="kghw9cbfr"/><path class="mcd1xobeq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-search-corner" /></template>
