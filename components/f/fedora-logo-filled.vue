<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vooe4-s0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vooe4-s0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fedora-logo-filled" /></template>
