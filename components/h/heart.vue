<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nq1jp1b9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nq1jp1b9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:heart" /></template>
