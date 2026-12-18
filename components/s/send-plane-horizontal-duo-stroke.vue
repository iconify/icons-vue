<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drfy9kbbg.css';
import '../../css/r/ry_uy78kc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drfy9kbbg"/><path class="ry_uy78kc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:send-plane-horizontal-duo-stroke" /></template>
