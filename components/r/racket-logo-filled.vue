<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifrho1qug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ifrho1qug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:racket-logo-filled" /></template>
