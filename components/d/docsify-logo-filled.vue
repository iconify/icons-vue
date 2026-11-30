<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bje0n9baq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bje0n9baq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:docsify-logo-filled" /></template>
