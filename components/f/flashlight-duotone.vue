<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jwdtrs73e.css';
import '../../css/i/ipruotblm.css';
import '../../css/k/ki-5h0s5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jwdtrs73e"/><path class="ipruotblm"/><path class="jwdtrs73e"/><path class="ki-5h0s5c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flashlight-duotone" /></template>
