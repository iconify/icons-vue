<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/z/zhbiqfbjj.css';
import '../../css/c/cf3uzcrzx.css';
import '../../css/g/g5_x70buo.css';
import '../../css/h/hcj6-sbll.css';
import '../../css/k/k-z3g5b2i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="wm-deco zhbiqfbjj"/><path class="cf3uzcrzx wm-deco"/><path class="g5_x70buo wm-k"/><path class="hcj6-sbll wm-a"/><path class="k-z3g5b2i wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:contact-round-blueprint" /></template>
