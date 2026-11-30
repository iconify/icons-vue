<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d8irik2rh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d8irik2rh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fathom-logo-filled" /></template>
