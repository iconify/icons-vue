<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qq4hvwbjj.css';
import '../../css/i/ifklzpgnv.css';
import '../../css/m/mb287_5md.css';
import '../../css/j/jjmdwv_7w.css';
import '../../css/l/ldxs-ebdf.css';
import '../../css/h/h60u1o8pt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qq4hvwbjj"/><path class="ifklzpgnv"/><path class="mb287_5md"/><path class="jjmdwv_7w"/><path class="ldxs-ebdf"/><path class="h60u1o8pt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:list" /></template>
