<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h_7eh66ip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h_7eh66ip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tina-logo-filled" /></template>
