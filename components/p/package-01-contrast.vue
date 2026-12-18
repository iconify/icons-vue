<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nyo7zp0ga.css';
import '../../css/v/v50bmacje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nyo7zp0ga"/><path class="v50bmacje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:package-01-contrast" /></template>
