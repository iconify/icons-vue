<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/may0skhur.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="may0skhur"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dash0-logo-filled" /></template>
