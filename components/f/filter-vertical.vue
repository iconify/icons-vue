<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lgq5_f8tt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lgq5_f8tt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-vertical" /></template>
