<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/djvn2lbsp.css';
import '../../css/t/t9vny28ww.css';
import '../../css/p/pfpu_3ppl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="djvn2lbsp"/><path class="t9vny28ww"/><path class="pfpu_3ppl"/><path class="djvn2lbsp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octagon-alert-duotone" /></template>
