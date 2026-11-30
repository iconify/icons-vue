<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o2uci9bxe.css';
import '../../css/m/myl6tccpd.css';
import '../../css/o/oq_zxfbcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o2uci9bxe"/><path class="myl6tccpd"/><path class="oq_zxfbcx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:axe-filled" /></template>
