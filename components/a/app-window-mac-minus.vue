<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/smpmel8wz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="smpmel8wz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:app-window-mac-minus" /></template>
