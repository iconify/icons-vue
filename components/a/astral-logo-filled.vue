<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtalg7bbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtalg7bbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:astral-logo-filled" /></template>
