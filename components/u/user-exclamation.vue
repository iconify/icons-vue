<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ix4t-9o9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ix4t-9o9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-exclamation" /></template>
