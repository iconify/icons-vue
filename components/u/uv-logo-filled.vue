<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzwf-rbcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzwf-rbcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:uv-logo-filled" /></template>
