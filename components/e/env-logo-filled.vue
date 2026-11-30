<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w97ro82bj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w97ro82bj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:env-logo-filled" /></template>
