<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfw6l007e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfw6l007e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-sagittarius" /></template>
