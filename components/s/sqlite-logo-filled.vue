<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uh7ad5vuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uh7ad5vuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sqlite-logo-filled" /></template>
