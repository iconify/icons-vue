<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwdspwltp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lwdspwltp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arch-linux-logo-filled" /></template>
