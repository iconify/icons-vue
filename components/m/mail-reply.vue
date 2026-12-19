<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ix3qgbb3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ix3qgbb3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-reply" /></template>
