<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fn1uedc3w.css';
import '../../css/p/ptg9utb3o.css';
import '../../css/h/hp-gu8klm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fn1uedc3w wm-k"/><path class="ptg9utb3o wm-k"/><path class="hp-gu8klm wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-high-sketch" /></template>
