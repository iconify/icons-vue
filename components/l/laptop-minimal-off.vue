<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lopyk6paw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lopyk6paw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:laptop-minimal-off" /></template>
