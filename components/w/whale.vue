<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/soys9o5nv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="soys9o5nv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:whale" /></template>
