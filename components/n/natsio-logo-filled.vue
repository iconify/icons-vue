<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dtz8rpbtf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dtz8rpbtf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:natsio-logo-filled" /></template>
