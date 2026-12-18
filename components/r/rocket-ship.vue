<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e03kzmg9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e03kzmg9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:rocket-ship" /></template>
