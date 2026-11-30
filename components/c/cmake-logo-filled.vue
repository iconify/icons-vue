<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nucjw908r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nucjw908r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cmake-logo-filled" /></template>
