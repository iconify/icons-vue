<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y963y-y_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y963y-y_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:adonisjs-logo-filled" /></template>
