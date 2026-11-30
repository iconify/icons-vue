<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-4xan8rj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-4xan8rj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nodemon-logo-filled" /></template>
