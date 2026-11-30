<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sfy472g9v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sfy472g9v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:firebase-logo" /></template>
