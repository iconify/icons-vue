<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/baf5hbbab.css';
import '../../css/v/vzf9tkl-b.css';
import '../../css/v/vxm7mrbra.css';
import '../../css/p/ptu9iebzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="baf5hbbab"/><path class="vzf9tkl-b"/><path class="vxm7mrbra"/><path class="ptu9iebzi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:heart-add-outline" /></template>
