<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dirb49b-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dirb49b-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fire-extinguisher-solid" /></template>
