<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rpdfiyboo.css';
import '../../css/r/rglu3gpid.css';
import '../../css/m/m3oaynjvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rpdfiyboo wm-k"/><path class="rglu3gpid wm-k"/><path class="m3oaynjvc wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:avatar-dino" /></template>
