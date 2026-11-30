<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on5-k1b2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="on5-k1b2w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:authentik-logo-filled" /></template>
