<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bjd0fubev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bjd0fubev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:launchpad-logo" /></template>
