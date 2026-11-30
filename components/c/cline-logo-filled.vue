<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h73a8zbfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h73a8zbfp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cline-logo-filled" /></template>
