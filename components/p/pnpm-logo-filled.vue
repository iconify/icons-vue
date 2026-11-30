<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cp8_s9bsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cp8_s9bsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pnpm-logo-filled" /></template>
