<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fjrw9ev7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fjrw9ev7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:deepnote-logo-filled" /></template>
