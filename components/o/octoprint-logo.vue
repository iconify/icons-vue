<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/okde5nb7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="okde5nb7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octoprint-logo" /></template>
