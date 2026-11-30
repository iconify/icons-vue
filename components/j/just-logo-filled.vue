<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sog8dsb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sog8dsb0v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:just-logo-filled" /></template>
