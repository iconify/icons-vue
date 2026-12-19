<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/v_3fqw2bz.css';
import '../../css/l/la-0hvz6v.css';
import '../../css/r/rfc99bboi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v_3fqw2bz"/><path class="la-0hvz6v"/><path class="rfc99bboi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle-company-logos-outline" /></template>
