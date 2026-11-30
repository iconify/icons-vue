<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fs31r2p4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fs31r2p4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fontforge-logo" /></template>
