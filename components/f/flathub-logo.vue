<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sj89vtmtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sj89vtmtl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flathub-logo" /></template>
