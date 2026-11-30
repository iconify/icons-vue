<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q5j-q4hia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q5j-q4hia"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nx-logo-filled" /></template>
