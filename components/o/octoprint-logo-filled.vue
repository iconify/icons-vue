<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bf5ixu70v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bf5ixu70v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octoprint-logo-filled" /></template>
