<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9s95pb7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9s95pb7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:turbopack" /></template>
