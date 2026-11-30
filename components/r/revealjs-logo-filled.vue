<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7ci2z9dg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7ci2z9dg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:revealjs-logo-filled" /></template>
