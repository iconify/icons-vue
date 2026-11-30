<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm-0ejvrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm-0ejvrz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stackshare-logo-filled" /></template>
