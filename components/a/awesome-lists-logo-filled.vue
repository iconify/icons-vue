<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bc3euxb-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bc3euxb-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:awesome-lists-logo-filled" /></template>
