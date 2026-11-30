<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xdos4ubvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xdos4ubvp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coderabbit-logo-filled" /></template>
