<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7z1-jbay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7z1-jbay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ansible-logo-filled" /></template>
