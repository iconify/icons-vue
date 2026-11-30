<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/scegrt-yg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="scegrt-yg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coding-ninjas-logo-filled" /></template>
