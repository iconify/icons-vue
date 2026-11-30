<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jsd-a7ldn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jsd-a7ldn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:github-actions-logo" /></template>
