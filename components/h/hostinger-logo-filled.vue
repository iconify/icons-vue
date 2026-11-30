<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mr9wm_bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mr9wm_bwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hostinger-logo-filled" /></template>
