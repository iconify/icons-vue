<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h2m3eccnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2m3eccnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kong-logo-filled" /></template>
