<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s37iqejet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s37iqejet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:wifi" /></template>
