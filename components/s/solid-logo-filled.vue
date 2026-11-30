<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iw1a66hbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iw1a66hbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:solid-logo-filled" /></template>
