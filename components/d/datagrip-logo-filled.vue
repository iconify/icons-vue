<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mneaychfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mneaychfz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:datagrip-logo-filled" /></template>
