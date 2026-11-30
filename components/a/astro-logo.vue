<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/epglesb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="epglesb6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:astro-logo" /></template>
