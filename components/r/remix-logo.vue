<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/peb-3bc7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="peb-3bc7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:remix-logo" /></template>
