<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/my32et4ii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="my32et4ii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:numpy-logo-filled" /></template>
