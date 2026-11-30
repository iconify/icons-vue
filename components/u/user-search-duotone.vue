<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e0t9rubgp.css';
import '../../css/k/kk51i4_oo.css';
import '../../css/s/srjde3olc.css';
import '../../css/r/rg-bdgbti.css';
import '../../css/b/bd4o-q5fz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e0t9rubgp"/><path class="kk51i4_oo"/><path class="srjde3olc"/><path class="kk51i4_oo"/><path class="rg-bdgbti"/><path class="srjde3olc"/><path class="bd4o-q5fz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-search-duotone" /></template>
