<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/we4uoibot.css';
import '../../css/u/uad3v2b7r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="we4uoibot"/><path class="uad3v2b7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-like-duo-solid" /></template>
