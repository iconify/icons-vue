<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/atf5g46ud.css';
import '../../css/l/l2n8eznpc.css';
import '../../css/n/n3lu8jj2b.css';
import '../../css/x/xgvn9epcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="atf5g46ud"/><path class="l2n8eznpc"/><path class="l2n8eznpc"/><path class="n3lu8jj2b"/><path class="xgvn9epcx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tablet-phone-duotone" /></template>
