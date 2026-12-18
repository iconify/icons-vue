<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hud_r31ep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hud_r31ep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-left" /></template>
