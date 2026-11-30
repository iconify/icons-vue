<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yspm9zbal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yspm9zbal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cinnamon-logo-filled" /></template>
