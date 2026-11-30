<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m30spybhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m30spybhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:icomoon-logo-filled" /></template>
