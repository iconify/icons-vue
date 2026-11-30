<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aoq66vb_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aoq66vb_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:aiohttp-logo" /></template>
