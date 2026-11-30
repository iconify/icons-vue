<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ig5gn2bey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ig5gn2bey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sparkle" /></template>
