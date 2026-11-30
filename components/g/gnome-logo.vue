<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/coka8ilye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="coka8ilye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gnome-logo" /></template>
