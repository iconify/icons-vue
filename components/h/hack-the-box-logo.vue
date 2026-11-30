<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivc4uho0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivc4uho0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hack-the-box-logo" /></template>
