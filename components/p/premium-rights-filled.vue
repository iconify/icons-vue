<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7g4vk4si.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7g4vk4si"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:premium-rights-filled" /></template>
