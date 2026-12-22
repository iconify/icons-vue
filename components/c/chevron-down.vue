<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oyw0rj3ba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oyw0rj3ba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-down" /></template>
