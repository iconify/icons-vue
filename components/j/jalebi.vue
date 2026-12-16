<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vw62-r_3g.css';
import '../../css/d/dp1y96ldo.css';
import '../../css/i/i3oktacjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vw62-r_3g wm-k"/><path class="dp1y96ldo wm-k"/><path class="i3oktacjn wm-deco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:jalebi" /></template>
