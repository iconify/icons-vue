<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tabbq1bxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tabbq1bxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:astro-logo-filled" /></template>
