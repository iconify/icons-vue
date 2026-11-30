<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0aopzbjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0aopzbjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:eclipse-che-logo-filled" /></template>
