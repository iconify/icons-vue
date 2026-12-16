<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/va9e1jb8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="va9e1jb8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:hourglass" /></template>
