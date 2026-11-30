<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ic-w20bva.css';
import '../../css/c/c43zmxbmn.css';
import '../../css/m/m4vec2b7h.css';
import '../../css/u/uok9aifay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ic-w20bva"/><path class="c43zmxbmn"/><path class="m4vec2b7h"/><path class="uok9aifay"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-filled" /></template>
