<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7ru3sb_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j7ru3sb_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudflare-one-one-one-one-logo-filled" /></template>
