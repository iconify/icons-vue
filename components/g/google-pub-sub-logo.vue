<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mno6fy0-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mno6fy0-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-pub-sub-logo" /></template>
