<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1wkoga-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1wkoga-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gnu-emacs-logo" /></template>
