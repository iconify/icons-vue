<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l4ljz1cgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l4ljz1cgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gleam-logo" /></template>
